# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-2.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-2.s`
Purpose: broad optimization corpus for AVX/AVX-512 instruction encoding choices. Important items: many `vandn*`, `vxor*`, `vpsub*`, `vmovdqa*/vmovdqu*`, mask/zero decorators, memory displacements, upper-register cases, broadcast memory forms, legacy `pcmpgt*`, and a PR-specific `vfnmadd231sd`. Integration role: VEX vs EVEX and compressed-disp optimization testing. Risks/study notes: huge matrix; best read by grouping algebraic idioms, move idioms, and memory tuple cases.
