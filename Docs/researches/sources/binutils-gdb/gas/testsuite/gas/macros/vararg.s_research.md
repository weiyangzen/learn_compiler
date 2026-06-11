# Research: sources/binutils-gdb/gas/testsuite/gas/macros/vararg.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/vararg.s`
Positive variadic-macro test using `arg1 : req` and `args : vararg`, recursively re-invoking `v1` while arguments remain. It emits `.long fooN` symbol references from the gathered list. Study note: this is the clearest visible example of GAS vararg macro syntax.
