# Research: sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_log_l_shft.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_log_l_shft.s`
Systematic logical left-shift coverage over negative and positive seeds for counts `0..31`. Expected values show that left shifts are purely bitwise and do not preserve sign; overflowed bits are discarded. Integration role is `<<=` execution coverage; study note is that negative/positive sections are intentionally symmetric except for initial top-bit state.
