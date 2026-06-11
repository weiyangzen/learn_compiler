# Research: sources/bpf-next/drivers/net/ethernet/apple/mace.h

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/apple/mace.h`
- Purpose: packed register layout and bitfield definitions for the Am79C940 MACE controller.
- Important symbols: `struct mace` models the spaced register file via `REG(x)`; bits like `XMTSV`, `UFLO`, `PROM`, `ENXMT`, `ENRCV`, `ADDRCHG`, `PHYADDR`, `LOGADDR`, `AUTO_PAD_XMIT`, `RS_*` define status/control semantics used all through `mace.c` and `macmace.c`.
- Dependencies/integration: shared by both PowerMac `mace.c` and Mac68k `macmace.c`.
- Study notes: the header shows why the drivers must serialize address/filter updates through `IAC`, and why receive paths must parse trailer status bytes.
