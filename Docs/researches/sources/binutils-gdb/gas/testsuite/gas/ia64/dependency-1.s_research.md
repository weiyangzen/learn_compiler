# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/dependency-1.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/dependency-1.s`
Very small dependency-analysis test with `.auto` and aligned `ldfs` followed by `stfd` using the same FP register. Label `foo` and the lack of explicit stops suggest this is probing GAS’s automatic dependency handling/scheduling diagnostics for IA-64. Coverage is narrow and mostly educational.
