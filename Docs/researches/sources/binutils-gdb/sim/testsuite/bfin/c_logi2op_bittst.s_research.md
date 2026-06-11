# Research: sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_bittst.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_bittst.s`
Large CC-flag regression for `BITTST` combined with `BITSET`, `BITCLR`, and `BITTGL`. Each mini-sequence captures `CC` into a register before and after mutation, so this file checks both bit contents and condition-code production. The main risk is register reuse obscuring which value represents a tested bit versus a stored `CC`; integration role is condition-code correctness for bit tests.
