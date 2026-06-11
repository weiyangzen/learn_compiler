# Research: sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_nbittst.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_nbittst.s`
Tests negated bit-test condition generation via `CC = ! BITTST(...)`. It follows the same pattern as `c_logi2op_bittst.s`, but expected `CC` captures are inverted, so this is specifically about condition-code negation semantics rather than bit mutation itself. Study note: register contents accumulate extra low bits over time, so later checks are not single-bit words anymore.
