# Research: sources/binutils-gdb/sim/or1k/sim-main.h

Source group: `group-000635-96547bab9808`
Grouped report: `Docs/researches/groups/group-000635-96547bab9808_research.md`

## `sources/binutils-gdb/sim/or1k/sim-main.h`
Thin OR1K simulator umbrella header that turns on `WITH_SCACHE_PBB`, pulls in OR1K opcode/descriptor headers, generic sim infrastructure, CGEN support, and the simulator-specific `or1k-sim.h`. Its integration role is to centralize the compile-time environment used by generated semantic code and runtime helpers. The main study note is that `WITH_SCACHE_PBB 1` materially affects the generated semantic dispatch paths seen in `sem-switch.c`/`sem.c`, especially predecoded branch-block handling.
