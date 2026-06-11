# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_rp.s

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shiftim_ahalf_rp.s`
- Purpose: arithmetic right shifts on mostly positive halfword data, including mixed `R?.H >>> imm` to `R?.L` cases.
- Key items: checks low-count and high-count behavior, plus preserved untouched halves in full 32-bit regs.
- Integration/risk/study: contrasts with the negative-input arithmetic right-shift file by making sign-fill effects minimal or absent.
