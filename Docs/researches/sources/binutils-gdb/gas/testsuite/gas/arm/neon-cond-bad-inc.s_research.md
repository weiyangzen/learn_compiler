# Research: sources/binutils-gdb/gas/testsuite/gas/arm/neon-cond-bad-inc.s

Source group: `group-000220-b37be5bf0b00`
Grouped report: `Docs/researches/groups/group-000220-b37be5bf0b00_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/neon-cond-bad-inc.s`
Shared include file for illegal conditional Neon-in-IT testing under ARMv7-A with `.fpu neon`, parameterized by enclosing ARM/Thumb mode. It targets the tricky instructions overlapping VFP syntax (`vmov`, `vcvt`, scalar/vector dyadic and monadic ops), and the study note is that only a few specific Neon forms may legally be conditionally encoded.
