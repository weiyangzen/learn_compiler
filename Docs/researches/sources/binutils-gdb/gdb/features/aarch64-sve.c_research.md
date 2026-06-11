# Research: sources/binutils-gdb/gdb/features/aarch64-sve.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-sve.c`
Purpose: hand-written dynamic builder for AArch64 SVE state, where register widths scale with runtime vector length. Important symbols/config: `create_feature_aarch64_sve`, many scalable vector/union types, `fpsr_flags`, `fpcr_flags`, `z0`-`z31`, predicates `p0`-`p15`, `ffr`, and `vg`. Dependencies/integration: used instead of fixed XML because SVE register width is target-dependent; integrates scalable FP/vector state into target descriptions. Risks/study: scale propagation (`128 * scale` for Z, `16 * scale` for P/FFR) is the core ABI rule; errors here break packet sizing.
