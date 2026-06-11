# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/callinfobug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/callinfobug.s`
- Purpose: Minimal parser regression for `.callinfo millicode`.
- Important symbols/configuration: Exports `divu,millicode`, enters `.proc`, then emits `.callinfo millicode`.
- Dependencies/integration: Exercises procedure metadata parsing without a real body.
- Risks/study notes: Useful for directive ordering/keyword acceptance rather than codegen.
