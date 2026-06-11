# Research: sources/bpf-next/arch/x86/crypto/twofish-x86_64-asm_64-3way.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/twofish-x86_64-asm_64-3way.S`
Purpose: x86_64 3-way parallel Twofish implementation used as a mid-sized bulk path between scalar and AVX.

Important symbols/configuration: exports `__twofish_enc_blk_3way` and `twofish_dec_blk_3way`. It packs each 128-bit block into paired 64-bit registers, runs combined `g1g2_3` round macros, and supports optional XOR-on-store for encryption via a boolean argument.

Dependencies/integration: used by [twofish_glue_3way.c] and indirectly by [twofish_avx_glue.c] for 3-block leftovers. Assumes the same context table layout as other Twofish assembly.

Risks/study notes: comments explicitly frame this as a tradeoff: more 64-bit rotates/shifts to unlock parallelism. The unusual 3-block granularity explains why mode glue has a dedicated CBC helper instead of reusing generic AVX CBC post-processing.
