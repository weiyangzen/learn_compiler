# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/thumb2-it.S

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/thumb2-it.S`
Purpose: comprehensive Thumb-2 IT-block test corpus. Important content is the `__thumb2__` guard and functions `it_1` through `it_8` plus `it_breakpoints`, covering executed/skipped paths, flag changes, branches inside IT blocks, mixed instruction sizes, and false positives from instruction halves/data; integration role is validating disassembly, stepping, and breakpoint placement around IT state.
