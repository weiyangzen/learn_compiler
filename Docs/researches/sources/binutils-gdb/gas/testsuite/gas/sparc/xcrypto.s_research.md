# Research: sources/binutils-gdb/gas/testsuite/gas/sparc/xcrypto.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sparc/xcrypto.s`
Purpose: positive coverage for OSA2015 extended crypto instructions. Important symbols/config: `xmpmul`, `xmontmul`, `xmontsqr` over immediate range 0..31. Dependencies/integration: opcode recognition and immediate range handling for xcrypto family. Risks/study notes: completeness across the selector range is the point.
