# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-equ-bad.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-equ-bad.s`
Purpose: negative test for `.set` register aliases crossing modes and widths. Important configuration is `.code64` aliases like `R18`, `lDI`, `xDI`, `x8`, `x9` followed by `.code32` uses that should become problematic for vector width, register availability, or operand-size expectations. Integration role is ensuring symbolized register aliases still obey mode-specific legality checks; risk/study note: the failure conditions are implicit, so this is best read alongside expected diagnostics in the harness.
