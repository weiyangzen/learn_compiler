# Research: sources/binutils-gdb/gas/testsuite/gas/sh/sh2a-pic.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/sh2a-pic.s`
Purpose: relocation parsing test for SH2A `movi20` with PIC/FDPIC-style suffixes. Important symbols/config: `#foo@GOT`, `#foo@GOTOFF`, `#foo@GOTFUNCDESC`, `#foo@GOTOFFFUNCDESC`. Dependencies/integration: ties SH2A immediate encoding support to relocation expression handling. Risks/study notes: immediate-size and relocation-kind interaction is the key edge.
