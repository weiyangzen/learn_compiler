# Research: sources/bpf-next/lib/zlib_inflate/inffixed.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_inflate/inffixed.h`
- Generated fixed Huffman decode tables for inflate’s fixed-block mode.
- Contains `lenfix[512]` and `distfix[32]`, which `zlib_fixedtables()` in `inflate.c` binds into the active state.
- Study note: this file is pure precomputed data, useful for understanding the fixed-tree decode shape without reading the generator.
