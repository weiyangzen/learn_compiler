# Research: sources/binutils-gdb/gas/testsuite/gas/macros/rept-count.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/rept-count.s`
Checks `\+` counting inside `.rept`, including nested `.rept` blocks where outer and inner counts are printed together. It is the repetition-counter counterpart to `count.s` and `irp-count.s`. Risk is scoping of the repeat index across nesting.
