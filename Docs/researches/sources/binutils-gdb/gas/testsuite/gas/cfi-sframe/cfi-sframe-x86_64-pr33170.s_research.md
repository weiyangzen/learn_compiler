# Research: sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-pr33170.s

Source group: `group-000222-0d4e57bd08f1`
Grouped report: `Docs/researches/groups/group-000222-0d4e57bd08f1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cfi-sframe/cfi-sframe-x86_64-pr33170.s`
Regression-style x86_64 procedure in a cold section with repeated `.cfi_restore`/`.cfi_remember_state` patterns and ordinary code in between. It targets robustness on messy, compiler-like unwind streams.
