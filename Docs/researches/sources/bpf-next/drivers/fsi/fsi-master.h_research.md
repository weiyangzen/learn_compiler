# Research: sources/bpf-next/drivers/fsi/fsi-master.h

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/fsi-master.h`
- Purpose: shared FSI master ABI for core and transport drivers, plus protocol and hardware-register constants reused across implementations.
- Important symbols: master register offsets (`FSI_MMODE`, `FSI_MRESP0`, etc.), protocol timing/retry constants, command/response encodings, `FSI_MASTER_FLAG_SWCLOCK`, and `struct fsi_master` callback table.
- Dependencies/integration: every master implementation and the core include this; hub/Aspeed hardware register programming and GPIO/ColdFire protocol encoders both rely on the constants here.
- Risks: it is a cross-cutting contract header; semantic changes ripple into all masters and the core.
- Study notes: read this before `fsi-core.c` and any master driver. It defines both the logical master interface and the low-level on-wire constants.
