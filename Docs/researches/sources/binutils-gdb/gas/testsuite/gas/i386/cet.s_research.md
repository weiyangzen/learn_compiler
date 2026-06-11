# Research: sources/binutils-gdb/gas/testsuite/gas/i386/cet.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/cet.s`
Purpose: positive CET instruction test across AT&T and Intel syntaxes, repeated under `.code16` inside a `.rept 2`. It covers shadow-stack, ENDBR, restore/write SSP operations, and mixed memory addressing, so it exercises parser support across syntaxes and code modes. Risk: unusual combination of `.rept`, syntax switch, and `.code16` can expose state-leak bugs.
