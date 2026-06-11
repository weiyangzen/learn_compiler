# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahh.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahh.s`
- Purpose: vector halfword arithmetic shifts on full D regs using `(V)` encoding.
- Key items: left shifts like `R4 = R4 << 9 (V)` and arithmetic right shifts like `R7 = R0 >>> 1 (V)` operate per 16-bit lane.
- Integration/risk/study: good lane-wise SIMD regression file; right-shift expectations make sign-extension differences visible per halfword.
