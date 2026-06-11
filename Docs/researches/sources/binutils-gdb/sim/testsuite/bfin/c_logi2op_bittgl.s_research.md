# Research: sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_bittgl.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_bittgl.s`
Tests `BITTGL` twice: first to build up a patterned word, then to toggle the same bits back to zero. The second half is important because it validates idempotence over two toggles rather than only one edge. Integration-wise this exercises stateful bit mutation; study note is that the expected progression is easier to read as XOR with a moving mask.
