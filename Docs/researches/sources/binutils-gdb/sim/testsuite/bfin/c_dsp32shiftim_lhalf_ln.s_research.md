# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhalf_ln.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_lhalf_ln.s`
- Purpose: logical left shifts on half registers with negative-style source patterns and mixed source/destination halves.
- Key items: `R?.L = R?.L << imm`, `R?.L = R?.H << imm`, and `R?.H = R?.L << imm`, plus large counts up to `15`.
- Integration/risk/study: unlike arithmetic-halfword files, this is about logical packing/truncation, not signed clamp; good for halfword writeback placement.
