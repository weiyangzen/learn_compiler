# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/parse/spacebug.s

Source group: `group-000227-91958c1a3e43`
Grouped report: `Docs/researches/groups/group-000227-91958c1a3e43_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/parse/spacebug.s`
- Purpose: Expression-evaluated `.space` regression.
- Important symbols/configuration: Emits eight words at `start`, then `.space 0x20 - (. - start)`, then label `foo`.
- Dependencies/integration: Exercises current-location `.` arithmetic inside a reservation directive.
- Risks/study notes: Useful for verifying exact fill sizing and no off-by-one errors in location-counter math.
