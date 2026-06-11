# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/load5.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/load5.s`
Purpose: tests `pushq sym@GOTPCREL(%rip)` and `{rex} pushq ...` forms. Integration role is ensuring GOTPCRELX logic does not mishandle `push` encodings. Risk/study note: push is a common edge case because it both reads memory and changes stack.
