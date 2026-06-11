# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4a-nofpu.s

Source group: `group-000266-33c6b0a9396e`
Grouped report: `Docs/researches/groups/group-000266-33c6b0a9396e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4a-nofpu.s`
- Purpose: generated acceptance test for `sh4a-nofpu`, adding SH4A memory-ordering, cache, and atomic-support instructions without FPU features.
- Important symbols/configuration: `.section .text`, label `sh4a_nofpu:`, SH4A-native instructions are `icbi`, `movco.l`, `movli.l`, `movua.l` (plain and post-increment), `prefi`, and `synco`.
- Dependencies: generated from `sh-opc.h` using `arch_sh4a_nofpu_up`; depends on inherited SH4 no-FPU system/cache instructions from earlier files.
- Integration role: validates assembler enablement for SH4A synchronization and cache-control instructions layered over the SH4 integer/system baseline.
- Risks and study notes: this file is important for toolchain correctness around concurrency-adjacent instructions, but it still only checks accept/reject behavior, not semantics. `movua.l` and the `movli.l`/`movco.l` pair are the clearest SH4A deltas to track.
