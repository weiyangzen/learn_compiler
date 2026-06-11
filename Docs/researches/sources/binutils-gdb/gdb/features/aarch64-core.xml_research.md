# Research: sources/binutils-gdb/gdb/features/aarch64-core.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-core.xml`
Purpose: canonical XML schema for AArch64 core integer register state and CPSR field semantics. Important symbols/config: feature name `org.gnu.gdb.aarch64.core`, `cpsr_flags` field map, `sp` typed as `data_ptr`, `pc` as `code_ptr`, `cpsr` as 32-bit flags. Dependencies/integration: consumed by remote target-description machinery and by the generator that emitted `aarch64-core.c`. Risks/study: bitfield names encode architectural meaning exposed in UI, so semantic mistakes propagate to register printing; use this file as the authoritative spec, not the generated C.
