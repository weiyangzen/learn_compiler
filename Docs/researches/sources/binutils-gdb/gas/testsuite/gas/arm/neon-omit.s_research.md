# Research: sources/binutils-gdb/gas/testsuite/gas/arm/neon-omit.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-omit.s`
Positive regression test for omitted optional arguments across many Neon mnemonics, followed by explicit three-argument forms and a couple of `vmov` lane aliases. It exists because omitted-operand parsing previously caused crashes or misparses; use it to understand default-operand insertion rules.
