# Research: sources/binutils-gdb/gold/testsuite/arm_fix_v4bx.s

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_fix_v4bx.s`
Tiny ARM file containing `bx r0` and `bx r15`, aligned on 256-byte boundaries for predictable matching. It exists only to test `--fix-v4bx` transformations, so the raw `bx` sites are the important symbols.
