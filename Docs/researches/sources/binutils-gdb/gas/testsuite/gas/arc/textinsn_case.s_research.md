# Research: sources/binutils-gdb/gas/testsuite/gas/arc/textinsn_case.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/textinsn_case.s`
Purpose: case-preservation/acceptance test for custom instruction names. Important symbols/config: `.cpu em`, `.extInstruction aes_qRoundF`, then use of mixed-case mnemonic. Dependencies: case handling in extension namespace. Integration role: ensures user-defined instruction names are not lowercased incorrectly or rejected. Risks/study: filename says “case”; that is the real edge.
