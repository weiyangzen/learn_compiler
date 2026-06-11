# Research: sources/binutils-gdb/gdb/features/i386/64bit-avx512.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/64bit-avx512.xml`
Purpose: XML source for 64-bit x86 AVX-512 additions. Important symbols/config: same register groups as the C file, with `vec128` for extra XMM regs and `v2ui128` for ZMM-high chunks. Dependencies/integration: authoritative schema for the compiled/generated feature. Risks/study: combines several AVX-512 sub-concepts in one feature, so partial support would require careful target-side negotiation.
