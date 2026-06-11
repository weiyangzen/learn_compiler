# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-scalar-shift-immediate.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-scalar-shift-immediate.s`
- Purpose: positive test for scalar AdvSIMD shift-immediate, narrowing, saturating, and rounding shift instructions.
- Important symbols/configuration: covers `sshr`, `ssra`, `srshr`, `srsra`, `shl`, `sqshl`, `sqshrn`, `sqrshrn`, `ushr`, `usra`, `urshr`, `ursra`, `sri`, `sli`, `sqshlu`, `uqshl`, `sqshrun`, `u[q]rshrn`, etc., with boundary immediate values.
- Dependencies: immediate-range handling for scalar SIMD shifts and narrowing ops.
- Integration role: regression coverage for legal immediate endpoints like `#64`, `#63`, `#32`, `#1`.
- Risks: some immediates look like architectural maxima, so this file is sensitive to off-by-one bugs in operand validation.
- Study notes: the narrowing ops make the destination/source-width relationship explicit.
