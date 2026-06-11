# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ptr2op_pr_neg_pr.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ptr2op_pr_neg_pr.s`
Arithmetic test for pointer-register subtraction `Preg -= Preg`. It walks each source register as the subtractor and checks the resulting 32-bit pointer values, including negative results represented in two’s complement. Integration role is pointer ALU coverage; main study point is that results are full 32-bit values, not address-size-truncated halves.
