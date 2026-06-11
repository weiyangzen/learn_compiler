# Research: sources/binutils-gdb/sim/testsuite/bfin/c_ptr2op_pr_sft_2_1.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_ptr2op_pr_sft_2_1.s`
Tests pointer-register shifts: copy, `<< 2`, `>> 2`, and `>> 1` across many `P` registers including `SP` and `FP`. It validates that pointer arithmetic instructions preserve full-width semantics and can freely move between pointer registers. Integration role is decode/execute coverage for pointer shift forms; risk is only that reused destination registers make each block stateful.
