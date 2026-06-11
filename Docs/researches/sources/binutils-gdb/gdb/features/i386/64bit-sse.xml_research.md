# Research: sources/binutils-gdb/gdb/features/i386/64bit-sse.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/64bit-sse.xml`
Purpose: XML source for 64-bit x86 SSE state. Important symbols/config: `xmm0` regnum 40, `vec128`, `i386_mxcsr`. Dependencies/integration: canonical source for generated SSE descriptions. Risks/study: same modeling pattern as 32-bit SSE but with twice the XMM register count.
