# Research: sources/bpf-next/lib/raid/xor/arm/xor-neon.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/arm/xor-neon.c`
- Builds a NEON-capable XOR implementation by reusing the generic `../xor-8regs.c` logic under NEON-friendly compiler settings, then emitting dispatch glue with `__DO_XOR_BLOCKS(neon_inner, ...)`.
- Important configuration is `__ARM_NEON__` plus GCC-only `#pragma GCC optimize "tree-vectorize"`; `NO_TEMPLATE` suppresses the generic template export. Study note: this is intentionally compiler-vectorized C, not explicit intrinsics.
