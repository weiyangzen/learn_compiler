# Research: sources/bpf-next/arch/x86/crypto/twofish_avx_glue.c

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/twofish_avx_glue.c`
Purpose: registers AVX-based Twofish ECB/CBC skcipher implementations, combining 8-way AVX, 3-way parallel, and scalar paths.

Important symbols/configuration: `TWOFISH_PARALLEL_BLOCKS=8`; ECB decrypt/encrypt tiers are 8-way AVX, 3-way x86_64 helper, then scalar; CBC decrypt similarly uses `twofish_cbc_dec_8way`, then `twofish_dec_blk_cbc_3way`, then scalar. Priority is 400.

Dependencies/integration: uses [twofish.h] and [ecb_cbc_helpers.h]. Feature gating is SSE/YMM xstate only.

Risks/study notes: this glue is more heterogeneous than the Serpent/Cast files because its leftover path is a dedicated 3-block implementation rather than only scalar. Study CBC decrypt across this file plus [twofish_glue_3way.c] to see how chaining responsibilities are split.
