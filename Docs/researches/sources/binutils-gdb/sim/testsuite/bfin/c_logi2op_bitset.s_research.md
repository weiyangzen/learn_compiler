# Research: sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_bitset.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_bitset.s`
Mirror test for `BITSET`, starting from zero and building byte-striped masks up to `0x80808080`. Important behavior is cumulative set persistence across groups 0-7, 8-15, 16-23, and 24-31. Integration role is basic bit-manipulation decode/execute coverage; risk is low.
