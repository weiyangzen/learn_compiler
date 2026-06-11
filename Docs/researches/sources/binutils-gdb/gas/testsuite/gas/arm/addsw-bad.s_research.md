# Research: sources/binutils-gdb/gas/testsuite/gas/arm/addsw-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/addsw-bad.s`
Purpose: bad Thumb immediate-encoding test for `subs/adds` on Cortex-A8. Important symbols/config: `.thumb`, unified syntax, `#0x496`. Dependencies: Thumb immediate encoding validator. Integration role: catches acceptance of values only valid in wider encodings. Risks/study: likely tied to “addsw” selection logic.
