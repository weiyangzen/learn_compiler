# Research: sources/binutils-gdb/gas/testsuite/gas/i386/iamcu-6.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/iamcu-6.s`
Purpose: include-driven positive IAMCU test that sets `.arch iamcu` and reuses `iamcu-1.s`. Important symbols/config: `.arch iamcu`, `.include "iamcu-1.s"`; integration role: confirms the shared instruction subset remains valid under explicit IAMCU selection; risks/study notes: mainly a directive/inclusion harness rather than new opcode coverage.
