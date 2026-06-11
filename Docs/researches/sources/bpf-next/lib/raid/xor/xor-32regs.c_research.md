# Research: sources/bpf-next/lib/raid/xor/xor-32regs.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/xor-32regs.c`
- Generic high-register-pressure scalar backend storing eight words in locals before XORing 2-5 sources.
- Exported as `xor_block_32regs` via `DO_XOR_BLOCKS(32regs, ...)`; this is the baseline non-prefetch “wide scalar” implementation used across many arches.
