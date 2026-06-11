# Research: sources/binutils-gdb/gas/testsuite/gas/i386/katmai.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/katmai.s`
Purpose: broad positive SSE/Katmai and MMX extension test, plus one intentionally bad `.insn` form near the end. Important symbols/config: label `foo`, many SSE scalar/vector ops, prefetches, `sfence`, MMX integer SIMD, final `.insn gs 0x0FAE/7, %edi`; integration role: early-SSE instruction coverage and oddball modrm-path regression; risks/study notes: despite the title, the file spans multiple closely related extension families.
