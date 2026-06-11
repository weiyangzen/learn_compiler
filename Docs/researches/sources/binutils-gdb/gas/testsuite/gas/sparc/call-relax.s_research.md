# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/call-relax.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/call-relax.s`
Purpose: relaxation test for turning `call` into shorter forms when possible. Important symbols/config: labels `foo`/`bar`, one internal `call bar, 0` and one `_undefined` call. Dependencies/integration: tests call relaxation without breaking undefined-symbol relocation behavior. Risks/study notes: defined vs undefined target contrast is the core point.
