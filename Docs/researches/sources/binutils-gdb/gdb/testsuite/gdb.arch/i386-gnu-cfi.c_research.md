# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-gnu-cfi.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-gnu-cfi.c`
Purpose: C driver for the custom CFI assembly. `main` calls external `gate`, passing `abort` cast to the expected function-pointer type and `NULL` data. Integration is purely to exercise unwinding through the assembly frame; risk is intentional abnormal control flow if the call actually reaches `abort`.
