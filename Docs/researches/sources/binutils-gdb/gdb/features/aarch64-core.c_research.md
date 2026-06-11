# Research: sources/binutils-gdb/gdb/features/aarch64-core.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-core.c`
Purpose: generated C builder for the base AArch64 core feature. Important symbols/config: `create_feature_aarch64_core`, `cpsr_flags`, registers `x0`-`x30`, `sp`, `pc`, `cpsr`. Dependencies/integration: uses `gdbsupport/tdesc.h` APIs and mirrors `aarch64-core.xml` for compiled-in target descriptions. Risks/study: register order and CPSR bit layout must match remote protocol/kernel expectations; this file is generated, so source edits belong in XML.
