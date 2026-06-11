# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-5.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-5.s`
Purpose: extends `x86-64-optimize-2.s` with explicit `{evex}` requests. Important items: include plus explicit EVEX on `vandnpd` and `vmovdqa*/vmovdqu*`. Integration role: verifies user-forced encoding overrides optimization heuristics. Risks/study notes: same underlying corpus, but the manual prefix directives are the point.
