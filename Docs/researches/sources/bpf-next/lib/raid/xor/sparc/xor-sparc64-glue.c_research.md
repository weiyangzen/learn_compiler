# Research: sources/bpf-next/lib/raid/xor/sparc/xor-sparc64-glue.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/sparc/xor-sparc64-glue.c`
- SPARC64 glue exports two assembly families, `VIS` and `Niagara`, by declaring their raw entrypoints and wrapping them with `DO_XOR_BLOCKS`.
- Integration objects are `xor_block_VIS` and `xor_block_niagara`; selection policy lives in `xor_arch.h`.
