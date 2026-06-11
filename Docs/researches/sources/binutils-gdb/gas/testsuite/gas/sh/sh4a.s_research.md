# Research: sources/binutils-gdb/gas/testsuite/gas/sh/sh4a.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/sh4a.s`
Purpose: positive SH4A non-DSP instruction test. Important symbols/config: `movli.l`, `movco.l`, `movua.l`, `icbi`, `prefi`, `synco`, and immediate `tst #128,r0`. Dependencies/integration: covers SH4A cache-control and unaligned-load syntax in a plain SH4A configuration. Risks/study notes: overlap with `sh4a-dsp.s` helps separate architecture-mode bugs from DSP-mode interactions.
