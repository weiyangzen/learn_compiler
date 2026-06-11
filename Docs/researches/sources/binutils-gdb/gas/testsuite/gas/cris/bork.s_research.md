# Research: sources/binutils-gdb/gas/testsuite/gas/cris/bork.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/bork.s`
Purpose: host/C-library-sensitive lexer test proving ISO-8859-1 bytes inside comments do not terminate the line early. It has no behavioral symbols beyond `start` and a single `nop`; integration is purely parser robustness. Risk: expected behavior can vary with host locale/libc handling.
