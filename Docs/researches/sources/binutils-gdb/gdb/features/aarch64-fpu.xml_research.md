# Research: sources/binutils-gdb/gdb/features/aarch64-fpu.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-fpu.xml`
Purpose: canonical XML for AArch64 FP/SIMD register layout and FP status/control fields. Important symbols/config: vector aliases, union `aarch64v`, explicit `v0` regnum `34`, rich `fpsr`/`fpcr` field documentation including AArch32-compat bits. Dependencies/integration: authoritative source for generated C and remote description interchange. Risks/study: descriptive comments carry architectural intent that disappears in generated C; use XML to understand why some apparently inactive bits are still modeled.
