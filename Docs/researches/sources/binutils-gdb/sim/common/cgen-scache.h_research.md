# Research: sources/binutils-gdb/sim/common/cgen-scache.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/common/cgen-scache.h`
- Purpose: declarations and macros for per-CPU execution cache state.
- Important symbols/config: `SCACHE_MAP`, `CPU_SCACHE` fields/macros, `USING_SCACHE_P`, profiling counters/macros, flush/lookup prototypes.
- Dependencies/integration: embedded into `CGEN_CPU`; used by engine and profiling code.
- Risks: many members only exist under build flags, so consumers must respect configuration; address hashing assumes power-of-two sizing.
- Study notes: pairs with `cgen-scache.c`; most users touch it via macros rather than struct fields directly.
