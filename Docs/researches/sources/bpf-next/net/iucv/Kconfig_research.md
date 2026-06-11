# Research: sources/bpf-next/net/iucv/Kconfig

Source group: `group-004084-d75c0d6e1f7d`
Grouped report: `Docs/researches/groups/group-004084-d75c0d6e1f7d_research.md`

## `sources/bpf-next/net/iucv/Kconfig`
Kconfig for S390 IUCV networking pieces.

Important symbols and configuration:
- `CONFIG_IUCV` is `def_tristate y if S390`; prompt indicates z/VM-only inter-user communication support.
- `CONFIG_AFIUCV` is `def_tristate m if QETH_L3 || IUCV`; it enables AF_IUCV sockets over z/VM IUCV or HiperSockets.

Dependencies and integration role:
- Both depend on `S390`; `AFIUCV` additionally follows `QETH_L3 || IUCV`.
- These symbols drive the `net/iucv/Makefile` object selection.

Risks and study notes:
- Feature availability is architecture- and environment-specific; the code later explicitly checks `machine_is_vm()` and runtime transport availability.
