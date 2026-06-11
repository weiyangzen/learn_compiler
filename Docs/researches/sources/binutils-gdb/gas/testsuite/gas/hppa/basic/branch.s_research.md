# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/branch.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/branch.s`
Broad PA-RISC 1.1 branch/control-flow test with labels (`branch_tests`, `movb_tests`, `comb_tests`, `addb_tests`, etc.) covering `bl/b/gate/blr/bv/be/ble`, compare-and-branch families, immediate/register branch variants, nullification `,n`, and bit branches. Integration role is parser/relocation coverage for branch target syntax and completer combinations; risks are positive-only coverage and sparse explicit corner cases for displacement reach or annul/nullify interactions.
