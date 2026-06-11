# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fp_fcmp.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/fp_fcmp.s`
Dense enumerator for floating compare predicates, testing `fcmp` in `sgl/dbl/quad` modes against the full predicate alias set (`false?`, `=T`, `!?<=`, `true`, etc.). This is valuable parser coverage because predicate spelling/alias handling is subtle and table-driven; study note is that it is more about mnemonic normalization than numeric behavior.
