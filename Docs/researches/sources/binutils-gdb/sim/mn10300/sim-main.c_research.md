# Research: sources/binutils-gdb/sim/mn10300/sim-main.c

Source group: `group-000630-da1df6b97510`
Grouped report: `Docs/researches/groups/group-000630-da1df6b97510_research.md`

## `sources/binutils-gdb/sim/mn10300/sim-main.c`
- Purpose: conditional inline inclusion shim.
- Important symbols/config: if `SIM_MAIN_INLINE` pulls this file through `sim-inline.c`, it includes `op_utils.c` under a `SIM_MAIN_C` guard.
- Dependencies: build-time inclusion model rather than normal compilation unit linkage.
- Integration role: allows helper functions to become inline-visible to generated simulator code for performance.
- Risks: including a `.c` file is intentionally nonstandard and can complicate debugging/symbol ownership if build flags differ.
- Study notes: this explains why `op_utils.c` exists both as source and as inlineable implementation payload.
