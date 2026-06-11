# Research: sources/binutils-gdb/gas/testsuite/gas/cris/labfloat.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/labfloat.s`
Purpose: parser disambiguation test proving labels like `0f`/`0b` are treated as local labels, not floating constants. `move.d 0f,r4` and `cmp.d 0b,r4` are the minimal reproducer. Integration role: lexer/parser correctness around numeric-label syntax.
