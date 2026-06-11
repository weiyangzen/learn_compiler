# Research: sources/binutils-gdb/gas/testsuite/gas/sh/err-le.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-le.s`
Purpose: mirror of `err-be.s` for the opposite mismatch. Important symbols/config: `-big` option with `.little` directive and expected `-little required` diagnostic. Dependencies/integration: same endianness-consistency path in GAS SH backend. Risks/study notes: paired with `err-be.s`; both should stay symmetric.
