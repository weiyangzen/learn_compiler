# Research: sources/binutils-gdb/gas/testsuite/gas/sh/dsp.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/dsp.s`
Purpose: small positive test for core SH DSP move and arithmetic instructions. Important symbols/config: global label `dsp_tests`; exercises `movs.w`, `movs.l`, `padd`, and `plds ... mach`. Dependencies/integration: hits SH DSP register classes (`x0/x1/y0/y1/m0/m1/a0/a1`) and load/store syntax in the SH assembler. Risks/study notes: compact coverage only; it is useful as a readable sanity sample compared with the exhaustive generated SH DSP files.
