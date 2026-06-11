# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh3-dsp.s

Source group: `group-000265-0464e8f3d6a5`
Grouped report: `Docs/researches/groups/group-000265-0464e8f3d6a5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh3-dsp.s`
- Purpose: acceptance list for the `sh3-dsp` profile, combining SH-3 MMU/control features with the DSP extension’s special registers, memory modes, and packed/parallel instructions.
- Important symbols/configuration: label `sh3_dsp:`; notable additions include system/control ops from SH-3 (`clrs`, `sets`, `ldtlb`, banked register moves, `SSR`/`SPC`) plus DSP-specific register transfers (`MOD`, `RS`, `RE`, `DSR`, `A0`, `X0/X1`, `Y0/Y1`), PC-relative DSP loads (`ldre`, `ldrs`), repeat/setrc control, and a large packed/DSP opcode family (`movs.*`, `movx.w`, `movy.w`, `pmuls`, `padd*`, `psub*`, `pand`, `pxor`, `por`, `pabs`, `pcopy`, `plds`, `psts`, `nopx`, `nopy`).
- Dependencies/integration role: this is the most encoding-dense file in the subset. Inline metadata shows nonstandard encoding helpers like `PPI`, `PPIC`, `PPI3`, `REPEAT`, DSP register classes, and addressing modes like `AS_PMOD_N`, which are critical to assembler back-end verification.
- Risks/study notes: DSP opcodes are structurally different from the rest of SH and rely heavily on special operand classes and packed encodings, so generator or opcode-table mistakes here are likely subtle. This file is the best study target for understanding how GAS models SH DSP parallel instruction formats alongside normal SH assembly.
