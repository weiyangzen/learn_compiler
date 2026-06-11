# Research: sources/bpf-next/arch/x86/crypto/sm4_aesni_avx2_glue.c

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/sm4_aesni_avx2_glue.c`
Purpose: registers AVX2/AES-NI SM4 ECB/CBC/CTR skciphers and reuses common AVX C helpers for most control flow.

Important symbols/configuration: `SM4_CRYPT16_BLOCK_SIZE = SM4_BLOCK_SIZE * 16`; ECB routes to shared `sm4_avx_ecb_encrypt/decrypt`, CBC decrypt to `sm4_avx_cbc_decrypt(..., sm4_aesni_avx2_cbc_dec_blk16)`, CTR to `sm4_avx_ctr_crypt(..., sm4_aesni_avx2_ctr_enc_blk16)`. All three algorithms use priority 500 and `walksize` 16 blocks.

Dependencies/integration: depends on [sm4-avx.h] common helpers and AVX2 assembly callbacks. Feature gate requires AVX, AVX2, AES, OSXSAVE, and usable SSE/YMM xstate.

Risks/study notes: ECB is shared with AVX glue and only differs by batch size limits at the registration/callback layer. Because blocksize is 1 for CTR, chunksize/walksize become important crypto API tuning fields.
