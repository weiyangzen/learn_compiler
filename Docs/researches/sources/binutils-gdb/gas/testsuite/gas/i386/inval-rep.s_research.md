# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval-rep.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval-rep.s`
Purpose: negative test for illegal `rep`-family prefixes on non-string arithmetic instructions. Important symbols/config: `rep/repe/repz/repne/repnz add`; integration role: prefix legality validation; risks/study notes: tiny file, but important because prefix parsing often happens before instruction-specific legality checks.
