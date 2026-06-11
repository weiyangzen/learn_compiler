# Research: sources/binutils-gdb/gas/testsuite/gas/cris/pushpop.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/pushpop.s`
Purpose: positive/negative coverage of CRIS push/pop built-in macros and near-miss stack-address forms that must not be canonicalized as pushes/pops. It uses many `[sp=sp±N]` loads/stores around actual `push`/`pop` calls. Risk/study: assembler pattern-recognition must be precise; comments document intended non-matches.
