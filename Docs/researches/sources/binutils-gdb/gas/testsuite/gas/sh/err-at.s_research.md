# Research: sources/binutils-gdb/gas/testsuite/gas/sh/err-at.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-at.s`
Purpose: syntax rejection test for invalid `@(...)` memory forms. Important symbols/config: uses `dg-error` and `dg-bogus` to distinguish syntax errors from wrong secondary diagnostics; valid controls are `@r0` and `@(r0,r0)`. Dependencies/integration: targets SH operand parser details around parenthesized indirect addressing and special `r0` pairing rules. Risks/study notes: useful for parser regressions because several near-miss spellings are intentionally mixed with accepted forms.
