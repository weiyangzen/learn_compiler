# Research: sources/bpf-next/lib/raid/xor/sparc/xor-sparc32.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/sparc/xor-sparc32.c`
- SPARC32 backend using `ldd/std` plus integer-register XORs across 64-byte chunks (`8` longs per iteration).
- `sparc_{2..5}` are wrapped into `xor_block_SPARC`. Risk: large clobber lists and unrolled inline asm make this sensitive to ABI/compiler expectations, with no tail handling beyond exact chunk loops.
