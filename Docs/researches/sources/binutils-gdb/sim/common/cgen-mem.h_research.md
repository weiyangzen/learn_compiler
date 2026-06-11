# Research: sources/binutils-gdb/sim/common/cgen-mem.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-mem.h`
- Purpose: inline memory accessor generators for CGEN simulators.
- Important symbols/config: `GETMEM*`, `SETMEM*`, `GETIMEM*`, `GETT*`, `SETT*` macro families for integer and FP modes.
- Dependencies/integration: wraps `sim_core_read_unaligned_*` / `sim_core_write_unaligned_*`, and records profiling hooks `PROFILE_COUNT_READ/WRITE`.
- Risks: “unaligned” routines are always used, so alignment faults are not modeled here; target/host endian translation helpers must already be defined correctly.
- Study notes: generated semantic code usually reads/writes memory via these macros rather than raw sim-core calls.
