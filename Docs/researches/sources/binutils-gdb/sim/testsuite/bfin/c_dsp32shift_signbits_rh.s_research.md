# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_signbits_rh.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_signbits_rh.s`
- Purpose: same `SIGNBITS` coverage, but the source operand is `Rn.H`, so this isolates sign-bit counting on upper 16-bit halves.
- Key items: repeated `R?.L = SIGNBITS R?.H` sequences with expected counts like `1`, `2`, `3`, `6`, and `0`.
- Integration/risk/study: useful for verifying halfword extraction before sign-counting and low-half destination packing; no ASTAT/flag side effects are validated.
