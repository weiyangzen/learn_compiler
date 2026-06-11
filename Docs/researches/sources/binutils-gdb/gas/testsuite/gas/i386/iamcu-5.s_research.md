# Research: sources/binutils-gdb/gas/testsuite/gas/i386/iamcu-5.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/iamcu-5.s`
Purpose: include-driven IAMCU test that enables `.sse2` and `.387` then reuses `iamcu-4.s`. Important symbols/config: `.arch .sse2`, `.arch .387`, `.include "iamcu-4.s"`; integration role: checks whether explicit extension directives alter IAMCU acceptance when source is reused; risks/study notes: dependency on included content is explicit, so analysis should focus on directive ordering rather than instruction text.
