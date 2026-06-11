# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-4.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-indirect-mov-4.s`
Purpose: warning testcase where an apparent restore load is actually arbitrary memory use because `%rbp` is no longer a frame anchor for that purpose. Symbols/config: `foo`; after many saves and local allocation, `movq 32(%rbp),%r15` is commented as not a true restore. Dependencies/integration: SCFI should warn about asymmetrical restore. Risks/study: important heuristic-boundary example.
