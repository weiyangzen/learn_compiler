# Research: sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_arith_shft.s

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_logi2op_arith_shft.s`
Systematic arithmetic right-shift coverage for counts `0..31`, split into negative and positive source values and grouped by shift range. Important symbols are just the repeated `imm32`/`CHECKREG` scaffolding; the real structure is the exhaustive progression of expected sign extension. Integration role is simulator correctness for `>>>=`; the main risk is missing that each block intentionally uses a different seed to make byte-lane effects visible.
