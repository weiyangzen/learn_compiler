# Research: sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_log_l_shft_astat.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_log_l_shft_astat.S`
Macro-driven ASTAT test for logical left shift. `__do`, `_do`, and `do` recursively generate cases, checking result value and only the expected ASTAT bits (`_AZ`, `_AN`, with the all-bits-set variant masking out `_V`/`_V_COPY` handling). This integrates as status-flag validation rather than value validation; the main study task is to mentally expand the macros and note that the test automatically walks all powers-of-two seeds.
