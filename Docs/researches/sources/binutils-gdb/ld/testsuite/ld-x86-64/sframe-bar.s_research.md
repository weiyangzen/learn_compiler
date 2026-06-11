# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/sframe-bar.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/sframe-bar.s`
Purpose: ordinary compiled function `bar(int)` with CFI, stack frame, branch to external `foo`, and GCC provenance comment. Integration role is source for SFrame/unwind conversion tests. Study note: nontrivial control flow and frame setup make it better than a trivial leaf.
