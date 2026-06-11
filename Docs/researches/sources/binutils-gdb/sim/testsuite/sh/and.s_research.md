# Research: sources/binutils-gdb/sim/testsuite/sh/and.s

Source group: `group-000666-1e3020b4e28f`
Grouped report: `Docs/researches/groups/group-000666-1e3020b4e28f_research.md`

## `sources/binutils-gdb/sim/testsuite/sh/and.s`
Purpose: tests SH `and`, immediate `and`, and byte-memory `and.b`. Important symbols are `_x/_y` data, `x`/`y` pointers, and progression from register ALU to `GBR`-relative memory update. Study note: `and.b #imm,@(r0,GBR)` is one of the few places here where memory and T-bit-adjacent behavior meet.
