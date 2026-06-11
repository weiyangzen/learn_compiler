# Research: sources/binutils-gdb/gas/testsuite/gas/sh/err-sh4a.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-sh4a.s`
Purpose: negative coverage for SH4A non-FP additions such as `movli.l`, `movco.l`, `movua.l`, `icbi`, `prefi`, and `synco`. Important symbols/config: many malformed operand combinations plus missing/excess operand cases. Dependencies/integration: validates new SH4A addressing restrictions, especially `movli.l`/`movua.l` forms and cache-control op syntax. Risks/study notes: these are architecture-extension edges where accidental acceptance of legacy forms is plausible.
