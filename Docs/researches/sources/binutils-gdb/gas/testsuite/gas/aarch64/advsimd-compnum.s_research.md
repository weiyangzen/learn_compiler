# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-compnum.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-compnum.s`
- Purpose: extends complex-number instruction coverage by including the ARMv8.3 base test and adding non-rotating `fadd` variants.
- Important symbols/configuration: `.include "advsimd-armv8_3.s"` and macro `three_same_no_rot`.
- Dependencies: include-path resolution and same AdvSIMD complex-number parser support as the included file.
- Integration role: composes shared coverage rather than duplicating the full `fcmla` / `fcadd` matrix.
- Risks: test intent depends on the included file content; changes there affect this file transitively.
- Study notes: useful example of testsuite reuse via textual include.
