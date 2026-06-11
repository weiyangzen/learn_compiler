# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-mov-bad.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-mov-bad.s`
- Purpose: focused negative test for an invalid AdvSIMD/GPR move form.
- Important symbols/configuration: single line `mov x0, v0.D[0]`.
- Dependencies: alias/parser rejection for lane-move syntax.
- Integration role: ensures the assembler does not accept an incorrect case/shape alias.
- Risks: extremely narrow; value comes from pinning one known-bad spelling.
- Study notes: likely checks case-sensitive element suffix handling or unsupported alias form.
