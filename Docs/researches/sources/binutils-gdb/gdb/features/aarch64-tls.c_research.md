# Research: sources/binutils-gdb/gdb/features/aarch64-tls.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-tls.c`
Purpose: hand-written builder for AArch64 TLS registers with optional second register. Important symbols/config: `create_feature_aarch64_tls`, mandatory `tpidr`, optional `tpidr2`, runtime parameter `count` with assertion `count >= 1`. Dependencies/integration: used when target descriptions must reflect one or two TLS system registers. Risks/study: optional register count is caller-driven, so mismatches between discovered hardware and emitted description would desynchronize register layouts.
