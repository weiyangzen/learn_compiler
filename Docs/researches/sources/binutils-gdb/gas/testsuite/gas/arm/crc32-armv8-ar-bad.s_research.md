# Research: sources/binutils-gdb/gas/testsuite/gas/arm/crc32-armv8-ar-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/crc32-armv8-ar-bad.s`
Purpose: negative CRC32 operand test. Important symbols/config: ARM/Thumb `crc32*` and `crc32c*` using `r15`. Dependencies: CRC32 register constraint validator. Integration role: ensures `pc` is rejected in all operand positions. Risks/study: symmetric ARM/Thumb coverage.
