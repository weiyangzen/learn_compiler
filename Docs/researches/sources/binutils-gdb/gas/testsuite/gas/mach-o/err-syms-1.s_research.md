# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/err-syms-1.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/err-syms-1.s`
Negative symbol-state test: `.local a` after `.globl a`, and `.local b` after `.private_extern b`, must diagnose conflicting prior declarations. It exercises Mach-O symbol attribute state transitions rather than storage layout. Study note: the file is useful for understanding attribute precedence rules.
