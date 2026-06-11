# Research: sources/binutils-gdb/gdb/features/i386/32bit-sse.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/32bit-sse.xml`
Purpose: XML source for 32-bit x86 SSE state. Important symbols/config: `vec128`, `i386_mxcsr`, `xmm0` regnum 32, `mxcsr` in `vector` group. Dependencies/integration: canonical source for generated SSE descriptions. Risks/study: comments are sparse; use field names and regnums to reason about protocol layout.
