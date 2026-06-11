# Research: sources/bpf-next/net/Makefile

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/Makefile`
Purpose: top-level build wiring for the networking tree.

Important symbols/configuration:
- Conditionally includes `9p/` via `obj-$(CONFIG_NET_9P) += 9p/`.
- Includes `appletalk/` via `obj-$(CONFIG_ATALK) += appletalk/`.
- Includes `atm/` via `obj-$(CONFIG_ATM) += atm/`.
- Core networking always builds `devres.o socket.o core/` plus several unconditional directories.

Dependencies/integration:
- Connects Kconfig symbols to subdirectory builds.
- For this subset, it is the direct build entry point for the shown 9P, AppleTalk, and ATM subtrees.

Risks:
- None in logic; this is straightforward object list wiring.

Study notes:
- Use alongside subsystem `Makefile`s to see which source files are always present vs gated by `PROC_FS`, `SYSCTL`, or feature suboptions.
