# Research: sources/binutils-gdb/gas/testsuite/gas/arm/macro-pld.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/macro-pld.s`
Purpose: macro vararg/token-pasting robustness with `pld`. Important symbols/config: macro `foo arg, rest:vararg` emits `\rest`, invoked with `pld [r0]` and `push {r0}`. Dependencies: macro scrubbing and bracket/comment handling. Integration role: ensures `pld` syntax survives macro expansion. Risks/study: parser hygiene more than ISA.
