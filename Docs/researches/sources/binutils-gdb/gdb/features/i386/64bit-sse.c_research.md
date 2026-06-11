# Research: sources/binutils-gdb/gdb/features/i386/64bit-sse.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/64bit-sse.c`
Purpose: generated builder for 64-bit x86 SSE/XMM state. Important symbols/config: vector aliases, union `vec128`, `i386_mxcsr`, `xmm0`-`xmm15`, `mxcsr`, and `regnum = 40`. Dependencies/integration: extends AMD64 core state with 16 XMM regs. Risks/study: the starting regnum anchors later AVX features; MXCSR flags are shared with 32-bit SSE.
