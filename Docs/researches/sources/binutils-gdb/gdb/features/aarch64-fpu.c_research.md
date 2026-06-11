# Research: sources/binutils-gdb/gdb/features/aarch64-fpu.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-fpu.c`
Purpose: generated builder for AArch64 SIMD/FP vector state. Important symbols/config: many vector aliases, unions `vnd/vns/vnh/vnb/vnq/aarch64v`, flags `fpsr_flags` and `fpcr_flags`, registers `v0`-`v31`, `fpsr`, `fpcr`, with `regnum = 34` anchoring numbering. Dependencies/integration: compiled description for NEON/FP state layered after core registers. Risks/study: union typing is what makes pretty register views possible; fixed starting regnum is protocol-relevant.
