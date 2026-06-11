# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/vsx-regs.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/vsx-regs.c`
Purpose: PowerPC VSX/Altivec inferior that populates vector registers and performs operations across function calls. Important symbols are `vector_fun` and vector locals `x`, `y`, `z`; study note is the explicit “next over” line meant to let GDB refetch registers before later vector-mutating instructions.
