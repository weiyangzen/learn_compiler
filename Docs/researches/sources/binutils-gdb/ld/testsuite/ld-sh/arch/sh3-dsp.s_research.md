# Research: sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh3-dsp.s

Source group: `group-000505-86663b2a6984`
Grouped report: `Docs/researches/groups/group-000505-86663b2a6984_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/arch/sh3-dsp.s`
- Purpose: generated exhaustive corpus for the `sh3-dsp` architecture, combining SH3 control-state features with the SH DSP extension.
- Important symbols/configuration: label `sh3_dsp:`; comments reference multiple ancestry guards including `arch_sh_dsp_up`, `arch_sh3_nommu_up`, and `arch_sh3_up`. The DSP-specific comments expose special encoding helpers like `PPI`, `PPIC`, `PPI3`, and `REPEAT`.
- Visible instruction coverage: beyond the normal SH integer set, this file exercises DSP control registers (`MOD`, `RE`, `RS`, `DSR`, `A0`, `X0/X1`, `Y0/Y1`), DSP memory moves (`movs.*`, `movx.w`, `movy.w`), repeat/set control (`setrc`, `repeat`), special loads (`ldre`, `ldrs`), and many packed/parallel arithmetic forms (`pmuls`, `paddc`, `psubc`, `pcmp`, `pabs`, `prnd`, `pshl`, `pand`, `pxor`, `por`, `psts`, `plds`).
- Dependencies/integration role: this is one of the most architecture-dense fixtures and likely serves as the canonical “all DSP encodings accepted” source for SH linker/assembler tests.
- Risks/study notes: the DSP region is encoding-heavy and much less mnemonic-obvious than the scalar ISA. Comments like `dct` and `PPI*` are critical for understanding why multiple source syntaxes map into packetized DSP forms. Study it in slices: privileged regs, DSP scalar moves, then packed parallel ops.
