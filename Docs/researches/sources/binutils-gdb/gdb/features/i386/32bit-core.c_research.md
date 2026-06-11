# Research: sources/binutils-gdb/gdb/features/i386/32bit-core.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/32bit-core.c`
Purpose: generated builder for 32-bit x86 core integer/segment/x87 state. Important symbols/config: `i386_eflags`, GPRs, segments, `st0`-`st7`, and x87 control/status registers. Dependencies/integration: base i386 description onto which Linux/SSE/AVX/segment extras are layered. Risks/study: combines integer and x87 legacy state in one block; fieldless EFLAGS bit 1 is intentionally present as an empty flag slot.
