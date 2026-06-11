# Research: sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/arm-it-bad.s`
Purpose: negative explicit IT misuse test. Important symbols/config: `it ne` followed by `moveq`, then stray `movgt`. Dependencies: IT condition matching and block termination rules. Integration role: catches inconsistent condition suffixes relative to IT state. Risks/study: small but canonical bad-IT example.
