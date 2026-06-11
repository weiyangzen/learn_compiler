# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-armv8_3.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-armv8_3.s`
- Purpose: positive test for ARMv8.3 complex arithmetic AdvSIMD instructions, mainly `fcmla` and `fcadd`.
- Important symbols/configuration: macros `three_same`, `three_element`, `three_same_rot`; rotates over `0/90/180/270` for `fcmla` and `90/270` for `fcadd`.
- Dependencies: ARMv8.3 feature support in the AArch64 assembler.
- Integration role: exercises both three-same and indexed-element encodings across lane sizes.
- Risks: assumes feature gating is handled by the test harness or assembler options not shown here.
- Study notes: `advsimd-compnum.s` reuses this file via `.include`, so it is a shared test-data source.
