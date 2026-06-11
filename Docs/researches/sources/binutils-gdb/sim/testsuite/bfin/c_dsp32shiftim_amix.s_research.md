# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_amix.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_amix.s`
- Purpose: mixed arithmetic-shift regression spanning halfword ops, vector ops, accumulator shifts, full-register immediate shifts, saturation, and signed/unsigned-looking data patterns.
- Key items: covers `R?.H/L << imm`, `R? << imm`, `ASHIFT R4 BY R1.L`, `A0 = A0 << 3`, `>>>`, and `(S)` forms.
- Integration/risk/study: broad integration file for decoder consistency across addressing domains; comments and some inline result notes disagree with `CHECKREG`, so the checks are authoritative.
