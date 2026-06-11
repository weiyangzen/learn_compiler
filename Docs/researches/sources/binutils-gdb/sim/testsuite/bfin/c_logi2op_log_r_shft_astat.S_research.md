# Research: sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_log_r_shft_astat.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_log_r_shft_astat.S`
ASTAT-focused companion to the logical right-shift test. The recursive macros start from `0x80000000` and walk rightward, checking when zero or negative status should be asserted after `>>=`. It depends on `test.h` flag constants and `testutils.inc`; the main risk is assembler-time macro complexity rather than runtime behavior.
