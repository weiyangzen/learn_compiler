# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-8.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-8.s`
Purpose: minimal smoke test for a single optimizable EVEX move. Important items: `vmovdqa32 %ymm1, %ymm2`. Integration role: tiny regression target, probably for a specific optimizer bug. Risks/study notes: meaning depends on external expected output, not visible complexity.
