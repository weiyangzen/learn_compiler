# Research: sources/binutils-gdb/gas/testsuite/gas/xtensa/err-pcrel.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xtensa/err-pcrel.s`
Purpose: negative test for forbidden `@pcrel` reloc usage. Important symbols/configuration: DejaGnu expects “relocation not allowed” for branch/immediate uses and “relocations do not fit” for `.short foo@pcrel`. Dependencies/integration: validates relocation-class restrictions in Xtensa backend. Risks/study: concise high-signal diagnostics testcase.
