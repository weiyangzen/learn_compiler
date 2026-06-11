# Research: sources/binutils-gdb/gdb/features/i386/64bit-avx512.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/64bit-avx512.c`
Purpose: generated builder for extensive 64-bit x86 AVX-512 state, including extra XMM/YMM registers, opmask registers, and ZMM high halves. Important symbols/config: `vec128`, `v2ui128`, `xmm16`-`xmm31`, `ymm16h`-`ymm31h`, `k0`-`k7`, `zmm0h`-`zmm31h`. Dependencies/integration: layered on top of 64-bit SSE/AVX/core state to describe complete AVX-512-capable register files. Risks/study: this is one of the denser generated features; distinguishing whole registers (`xmm16+`) from upper halves (`ymm*h`/`zmm*h`) is essential.
