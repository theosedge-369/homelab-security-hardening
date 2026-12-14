# Home lab security hardening

I'm a threat intelligence and malware analyst. At home I run a small lab where AI coding agents build and test software for me. This write-up covers how I audited that lab, what I found, what I changed, and what's still on my list.

It's written from my own notes. Addresses, host names, account names, keys, port numbers and software versions are left out on purpose.

## Why I did this

In March 2026 the axios package on npm was hit by a supply chain attack ([advisory](https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-002/)). Around the same time I was giving AI coding agents more and more access to my machines. That left me with two questions:

1. Did anything bad land on my machines?
2. If an AI agent on my network did something it shouldn't, how far could it get?

## What's in the lab

| Device | Its job |
| --- | --- |
| Build host (Linux mini PC) | AI agents build and test code here |
| Agent host | The AI agents' accounts and the shared mailbox tools live here |
| Personal laptop | For the lab it's only a remote control |
| Storage server (NAS) | Storage, backups and a few small bots in containers, including a self-hosted threat-intel bot |

The devices reach each other over a mesh VPN, a private encrypted network between my own machines.

```mermaid
flowchart LR
  Laptop["Personal laptop<br/>(remote control only)"] -->|mesh VPN, SSH keys| Agent["Agent box<br/>(AI agent accounts)"]
  Laptop -->|mesh VPN, SSH keys| Build["Build box<br/>(builds and tests)"]
  Agent -->|backup path only| NAS["NAS<br/>(storage, backups)"]
  Agent -.->|blocked by firewall| Home["Rest of home network"]
  Agent -.->|blocked by access rules| Build
```

## How I think about the risk

- **AI agents are untrusted code.** They can be wrong, and they can be tricked by text they read (prompt injection). So each one gets its own account, only the access its job needs, and no admin rights.
- **Admin rights are for a human.** Every `sudo` step is mine. Agents never hold it.
- **What an agent reads is data, not orders.** Only I approve changes.
- **One bad device shouldn't open up the rest.** Machines are fenced from each other by default.
- **My personal laptop stays out of agent work.**

## Step 1: Check for compromise

I swept my laptop and the build box for the published indicators of compromise from the axios attack. Both came back clean.

- One early hit was a false positive: unrelated packages that happened to share the bad version number. The lockfile also predated the attack by weeks, which ruled it out.
- The build box had no npm at all. Its tools were native installs and compiled binaries.

## Step 2: Audit what I was running

The build box also ran a long-running service in Docker back then, one that held live signing keys. My audit found three problems:

| Finding | Why it matters |
| --- | --- |
| Containers running as root | A container escape would mean full control of the machine |
| Control (RPC) ports listening on every network interface | Anything on my network could talk to the service's control interface |
| An AI coding tool on the same machine as live signing keys | One bad command, or one injected instruction, could reach the keys |

**What I did:** I shut that service down for good and removed its keys. The build box now has one job.

**The lesson I keep:** high-value secrets and AI agents don't share a machine.

## Step 3: Lock down remote access

- **Mesh VPN access rules.** The default rule let every device reach every other device. I changed it so only devices I own as a person get access. Machines that run bots or agents carry a tag, and a tagged machine can't start a connection to my other devices. The VPN's rule preview showed the bot machine could reach nothing. A live connection test from that machine is still on my list.
- **SSH keys only.** On the agent box: password and keyboard-interactive logins off, root login off, only named accounts allowed, agent forwarding and X11 off. I tested that a login without a key gets "Permission denied" and never asks for a password.
- **NAS SSH cleanup.** Password sign-in is off, and the list of allowed keys is down to the one from my laptop.
- **A restricted key for a helper machine.** One helper machine's key to the NAS is locked to a forced command, a short allowlist script, with no port forwarding, no agent forwarding and no terminal. I tested an allowed command and a blocked one before trusting it.
- **Home router.** I removed old port forwards I no longer needed, turned off UPnP so devices can't open ports on their own, and turned off the guest network.
- **No lockouts.** I make SSH changes at the machine's own keyboard, and I prove I can still get in before I walk away.

## Step 4: Least privilege for AI agents

**On the agent box:**

- Each agent runs under its own standard account with no admin rights.
- Home folders are private. Even my admin account can't read an agent's files without `sudo`.
- Where one account has to act as another, the `sudo` rule allows exactly one wrapper script, pinned by its SHA-256 hash. I tested that a shell, or any other script, gets refused.
- **The credential broker.** The GitHub credentials for the agents' shared mailbox belong to a separate account. Agents can only call one "send" command. The posting token is created inside that command and is never printed. I tested that asking for it directly exits with an error and prints nothing.
- **Fail-closed hooks.** An AI coding tool's safety hook blocks every action unless the hook explicitly answers "allow". A blank or broken answer means no.
- **Secret search after setup.** I searched the files an agent can read for token patterns (OAuth access and refresh tokens, Bearer headers, client secrets). Nothing turned up.

**On the NAS:**

- The account the agent box uses for backups can read and write one shared folder only, and the file copy service is the only app it can use.
- When the NAS offered to open that service to every device, I said no.

## Step 5: Network fencing

- **Host firewall on the agent box.** A packet filter rule set lets the agent box reach the internet but blocks it from opening connections to the rest of my home network, including the router's admin page and my laptop. It has one exception: the agents' backup job can reach the NAS's file-copy port and nothing else there. The install script tests that other NAS ports and the router are refused, and only locks the rules in if those tests pass. A health check compares the live rules with a pinned copy every five minutes.
- **NAS firewall.** The backup service accepts connections from the agent box only. My existing rules stayed as they were.
- **Build sandbox.** My first build pipeline ran graded builds in a cage with no network access, with dependencies downloaded ahead of time and pinned by hash, and a check proved the graded run couldn't reach the network. I rebuilt the pipeline since, and the cage isn't on the new one yet.

## Step 5b: A stricter sandbox I designed earlier

Before my current pipeline, I designed a fenced-off build sandbox for an AI coding agent, and in June 2026 it was built and tested. It's layered, so one failure doesn't open everything:

- **Its own virtual machine** with hard caps on CPU, memory and disk, and its network link switched off by default.
- **Default-deny outbound traffic** inside the VM, with my home network's address ranges hard-blocked and IPv6 turned off.
- **A second block on the host**, kept in its own rule table so it can't override or flush the host's existing firewall rules.
- **An allowlist proxy**, so the agent could reach only two outside services: the package registry and the AI model's API.
- **A one-way handoff for code.** The agent never had write access to the real repository. Its work left as a patch, was scanned for secrets and applied on the host, and only a person could push it.
- **Tested the way an attacker would try.** The test suite ran with the link down and with it up, assumed the agent was already compromised, and checked that the fence held after a reboot. I also packaged the design and scripts so a different AI model could hunt for escapes.

That sandbox is switched off now, and its network link stays down until I need it.

## Step 6: Change control and recovery

- **Every admin change follows the same pattern:** a script with a dry run first, a typed YES, a backup taken before any change, and an undo command printed up front.
- **Show the block before trusting the pass.** Before the real install, I ran a deliberately bad install file and confirmed it was refused with nothing changed. Every check has to tell "not there" apart from "couldn't look".
- **Nothing merged on its own.** On my first build pipeline, AI-written code had to pass tests written before the code, and it merged only after I typed "yes" at the review step.
- **Backups.** A nightly job on the build box takes an encrypted snapshot of its setup. The decryption key also lives on paper, offline, and I've tested that copy.

## What I'd tell a team

- Give an AI agent the access you'd give a new contractor on day one: its own account, one job, no admin.
- Keep secrets and automation on separate machines, or at least separate accounts.
- Test that the block works, not just that the allowed path works.
- Write the undo before you make the change.

## What's next

- Put the network-fenced build sandbox on the new pipeline.
- Recheck everything after every major OS update.

## How I used AI for this

I used AI assistants, mostly Claude, to research, draft checklists and write the setup scripts. I ran every admin step myself, read each dry run, and checked each result before moving on.
