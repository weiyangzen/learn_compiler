# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/cbcond-diag.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/cbcond-diag.s`
Purpose: negative coverage for CBCOND immediate range checking. Important symbols/config: `cwbe %o1, +32,1f` and `cwbe %o1, -17,1f`, both outside simm5. Dependencies/integration: immediate parsing and range diagnostics for CBCOND encodings. Risks/study notes: compact overflow boundary test.
