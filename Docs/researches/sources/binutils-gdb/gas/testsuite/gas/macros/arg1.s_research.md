# Research: sources/binutils-gdb/gas/testsuite/gas/macros/arg1.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/arg1.s`
Macro argument whitespace regression: `test` takes three arguments and emits bytes from expressions, including `\ arg3` with whitespace before substitution. The calls intentionally include CPP-like spacing around `0x10 + N`. Integration role is macro-argument tokenization and whitespace preservation.
