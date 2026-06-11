# Research: sources/binutils-gdb/gas/testsuite/gas/arm/archv6t2-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv6t2-bad.s`
Purpose: extensive negative test for ARMv6T2 bitfield, movw/movt, ld/st, and `movs` constraints. Important symbols/config: invalid PC usage, bad bit ranges, invalid immediates, writeback hazards, and PR-specific regressions. Dependencies: parser and semantic validator for new v6T2 ops. Integration role: high-signal error corpus. Risks/study: comments explain each rejected class; use them as spec summary.
