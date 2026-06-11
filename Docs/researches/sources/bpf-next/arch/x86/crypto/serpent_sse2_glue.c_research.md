# Research: sources/bpf-next/arch/x86/crypto/serpent_sse2_glue.c

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/serpent_sse2_glue.c`
Purpose: registers SSE2-based Serpent skcipher implementations and provides C-side CBC decrypt support for x-way decryptors.

Important symbols/configuration: priority 400; `serpent_decrypt_cbc_xway()` handles in-place CBC decrypt by buffering `SERPENT_PARALLEL_BLOCKS - 1` ciphertext blocks, calling `serpent_dec_blk_xway()`, then XORing all but the first block with prior ciphertext. ECB/CBC walking uses shared helper macros.

Dependencies/integration: depends on [serpent-sse2.h] for arch-specific x-way helpers and on [ecb_cbc_helpers.h]. Feature gate is simple `boot_cpu_has(X86_FEATURE_XMM2)`.

Risks/study notes: unlike AVX/AVX2 Serpent, CBC decrypt chaining is not encoded in assembly here. The temporary buffer size changes with architecture because `SERPENT_PARALLEL_BLOCKS` is 4 or 8.
