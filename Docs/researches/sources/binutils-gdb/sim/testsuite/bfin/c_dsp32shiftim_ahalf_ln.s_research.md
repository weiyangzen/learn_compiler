# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_ln.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_ln.s`
- Purpose: arithmetic left shifts on half registers with negative-heavy inputs, covering `R?.L`/`R?.H` as both sources and destinations.
- Key items: patterns include `R?.L = R?.L << imm`, `R?.L = R?.H << imm`, and `R?.H = R?.L << imm` with large counts up to `15`.
- Integration/risk/study: useful for halfword truncation and sign-sensitive left-shift behavior; some setup blocks are more chain-oriented than directly checked, so traceability relies on later `CHECKREG`s.
