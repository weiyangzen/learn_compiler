# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_2-a-illegal.s

Source group: `group-000213-e07e6f63b55f`
Grouped report: `Docs/researches/groups/group-000213-e07e6f63b55f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/armv8_2-a-illegal.s`
Very focused negative test for `msr uao, #imm4`, using values outside the legal 4-bit immediate domain. It depends on PSTATE immediate-range checking and serves as a narrow boundary-regression test; risk is minimal.
