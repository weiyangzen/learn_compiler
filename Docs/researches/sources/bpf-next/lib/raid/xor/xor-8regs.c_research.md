# Research: sources/bpf-next/lib/raid/xor/xor-8regs.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/xor-8regs.c`
- Minimal generic scalar XOR routines for 2-5 sources, operating directly on `p1[0..7]` each iteration.
- `NO_TEMPLATE` can suppress exporting `xor_block_8regs`, which is how ARM NEON reuses the code for compiler vectorization. Risk: there is no remainder handling or runtime validation here.
