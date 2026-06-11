# Research: sources/binutils-gdb/gas/testsuite/gas/sh/sh4a-dsp.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/sh4a-dsp.s`
Purpose: positive coverage for SH4A plus DSP-visible instructions. Important symbols/config: `movli.l`, `movco.l`, `movua.l`, `icbi`, `prefi`, `synco`, plus SH4-only system-register/cache ops (`dbr`, `sgr`, `movca.l`, `ocbi/ocbp/ocbwb`, `pref`). Dependencies/integration: ensures coexistence of SH4A cache/memory ops with DSP-capable architecture selection. Risks/study notes: architecture inheritance matters; comments explicitly flag instructions present in SH4 but absent in SH3-DSP.
