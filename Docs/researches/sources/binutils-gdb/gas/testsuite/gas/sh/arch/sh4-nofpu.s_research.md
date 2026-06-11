# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4-nofpu.s

Source group: `group-000266-33c6b0a9396e`
Grouped report: `Docs/researches/groups/group-000266-33c6b0a9396e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4-nofpu.s`
- Purpose: generated positive test for `sh4-nofpu`, covering SH4 non-FPU system/cache instructions while excluding floating-point extensions.
- Important symbols/configuration: `.section .text`, label `sh4_nofpu:`, no local additions section content, but inherited instructions include SH4 no-FPU deltas such as `SGR`/`DBR` moves, `movca.l`, and cache ops `ocbi`, `ocbp`, `ocbwb`.
- Dependencies: generated from `sh-opc.h` architecture tags including `arch_sh4_nommu_nofpu_up`; assembled by GAS tests under SH4 no-FPU mode.
- Integration role: checks that SH4 privileged/cache-management instructions are enabled even when FPU support is absent, while still inheriting SH3-era control-register and TLB instructions.
- Risks and study notes: this file’s “introduced” section is empty because the actual deltas come from ancestor `sh4-nommu-nofpu`; understanding failures requires tracing the ancestry comments. `movca.l` and cache ops are ABI/tooling-relevant because they affect memory-system semantics despite being just syntax tests here.
