# Research: sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/x86-64-pcrel.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/ilp32/x86-64-pcrel.s`
Purpose: x32 PC-relative immediate coverage for symbolic differences and direct symbol immediates across byte/word/dword/qword forms. Important symbols/config: `xtrn - .`, `movabs`, `movabsq`; integration role: validates whether PC-relative symbolic expressions are accepted and encoded consistently under x32; risks/study notes: compare symbolic-difference immediates versus plain symbol immediates, since they map to different relocation behavior.
