# Research: sources/bpf-next/lib/raid/xor/arm64/xor-neon-glue.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/arm64/xor-neon-glue.c`
- AArch64 SIMD glue generator: `XOR_TEMPLATE(name)` emits guarded wrappers and `xor_block_template` objects for both `neon` and `eor3`.
- Uses `scoped_ksimd()` from `<asm/simd.h>` to bracket SIMD usage. Study note: this file is pure integration scaffolding; actual math lives in `xor-neon.c`.
