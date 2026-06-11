# Research: sources/binutils-gdb/gas/testsuite/gas/sh/err-mova.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-mova.s`
Purpose: negative test for `mova` PC-relative constraints. Important symbols/config: labels `negative`, `start`, `aligned`, `unaligned`; expected errors for negative/past-target or unaligned destinations. Dependencies/integration: exercises SH `mova` offset computation, alignment enforcement, and range checking. Risks/study notes: alignment and sign/range checks are easy relocation-regression points.
