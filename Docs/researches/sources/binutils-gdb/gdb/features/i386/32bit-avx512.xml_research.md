# Research: sources/binutils-gdb/gdb/features/i386/32bit-avx512.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/32bit-avx512.xml`
Purpose: XML source for 32-bit x86 AVX-512 mask and ZMM-high state. Important symbols/config: `k0`-`k7`, vector `v2ui128`, `zmm0h`-`zmm7h`. Dependencies/integration: authoritative spec for generation and remote negotiation. Risks/study: this feature assumes the base SSE/AVX pieces are also present.
