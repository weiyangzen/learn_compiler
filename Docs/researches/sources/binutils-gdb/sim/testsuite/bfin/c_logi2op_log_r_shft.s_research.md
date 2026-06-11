# Research: sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_log_r_shft.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_log_r_shft.s`
Systematic logical right-shift regression for negative and positive seeds across all shift count ranges. Unlike arithmetic shift tests, negative inputs must zero-fill from the left, which the expectations make explicit. Integration role is `>>=` coverage; the structure closely mirrors the left-shift file for comparison.
