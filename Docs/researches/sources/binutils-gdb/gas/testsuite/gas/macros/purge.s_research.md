# Research: sources/binutils-gdb/gas/testsuite/gas/macros/purge.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/purge.s`
Case-sensitivity and lifecycle test for `.purgem`: defines `MACRO1`/`macro2`, invokes them under multiple casings, purges them, redefines them, and purges again. It checks both invocation lookup and removal behavior. Risk is symbol-table normalization for macro names.
