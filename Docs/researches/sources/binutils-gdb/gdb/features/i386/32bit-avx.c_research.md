# Research: sources/binutils-gdb/gdb/features/i386/32bit-avx.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/32bit-avx.c`
Purpose: generated builder for 32-bit x86 AVX high halves of YMM registers. Important symbols/config: registers `ymm0h`-`ymm7h`, each 128-bit `uint128`. Dependencies/integration: extends SSE/XMM state to model full 256-bit YMM registers via split lower/upper representation. Risks/study: only upper halves are described here; consumers must combine with SSE `xmm*` state.
