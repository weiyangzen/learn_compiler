# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/addi.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/addi.s`
Immediate-add coverage for `addi/addio/addit/addito` and their `tsv`, `tc`, and combined completers using a single representative literal `123`. It depends on HPPA immediate-field parsing and completer ordering, and serves as positive syntax coverage rather than exhaustive field-range validation; study note is that completer permutation handling is the real target, not arithmetic semantics.
