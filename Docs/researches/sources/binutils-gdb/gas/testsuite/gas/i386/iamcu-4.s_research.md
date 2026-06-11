# Research: sources/binutils-gdb/gas/testsuite/gas/i386/iamcu-4.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/iamcu-4.s`
Purpose: invalid IAMCU instruction sample using x87 (`fcos`) and SSE2 (`addpd`) instructions. Important symbols/config: two instructions only; integration role: negative coverage for architecture restrictions in IAMCU mode; risks/study notes: the file is valuable precisely because it mixes two different extension classes, so diagnostics may differ by feature gate.
