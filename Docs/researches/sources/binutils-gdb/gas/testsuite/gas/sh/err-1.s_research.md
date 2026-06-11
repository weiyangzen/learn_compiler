# Research: sources/binutils-gdb/gas/testsuite/gas/sh/err-1.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/err-1.s`
Purpose: negative test ensuring undefined external targets in `bt` and `bra` produce diagnostics instead of crashes. Important symbols/config: `dg-do assemble`, label `start`, expected `dg-error "undefined symbol"`. Dependencies/integration: exercises symbol resolution during SH branch parsing and fixup creation. Risks/study notes: this is about robust error handling, not encoding correctness.
