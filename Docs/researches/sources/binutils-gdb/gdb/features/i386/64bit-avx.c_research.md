# Research: sources/binutils-gdb/gdb/features/i386/64bit-avx.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/64bit-avx.c`
Purpose: generated builder for 64-bit x86 AVX high halves. Important symbols/config: `ymm0h`-`ymm15h`, each 128-bit. Dependencies/integration: extends 64-bit SSE state to full YMM width. Risks/study: same split-register model as 32-bit AVX; feature must be combined with lower XMM registers.
