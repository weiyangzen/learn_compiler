# Research: sources/bpf-next/net/bluetooth/bnep/Makefile

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/bnep/Makefile`
- Purpose: Build rules for the BNEP submodule.
- Important symbols: `bnep-objs := core.o sock.o netdev.o`.
- Dependencies: `CONFIG_BT_BNEP`.
- Integration role: Packages data-plane, socket-control, and netdevice pieces into one `bnep.o`.
- Risks: None beyond config-driven inclusion.
- Study notes: Clean separation aligns with protocol core vs control socket vs netdevice implementation.
