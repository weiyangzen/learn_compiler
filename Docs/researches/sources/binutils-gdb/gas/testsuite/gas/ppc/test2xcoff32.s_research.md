# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/test2xcoff32.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/test2xcoff32.s`
Purpose: realistic XCOFF32 function-descriptor and TOC usage example. Symbols/config: external `.printf`, `main[DS]` descriptor, `.main` body with stack frame and TOC load `LC..1(2)`, local string `LC..0`. Integration role: integration-style test for standard XCOFF ABI conventions rather than isolated opcode syntax. Risks/study: helpful if learning XCOFF function descriptors and TOC-based calls.
