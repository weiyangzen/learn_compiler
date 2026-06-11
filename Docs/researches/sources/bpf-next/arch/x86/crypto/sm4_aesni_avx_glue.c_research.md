# Research: sources/bpf-next/arch/x86/crypto/sm4_aesni_avx_glue.c

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/sm4_aesni_avx_glue.c`
Purpose: common AVX/AES-NI SM4 implementation layer plus module registration for AVX-width ECB/CBC/CTR.

Important symbols/configuration: `SM4_CRYPT8_BLOCK_SIZE`; assembly entry points for 4-block, 8-block, CTR8, CBC-dec8; exported helper APIs `sm4_avx_ecb_encrypt/decrypt`, `sm4_cbc_encrypt`, `sm4_avx_cbc_decrypt`, `sm4_avx_ctr_crypt`. ECB decrypt/encrypt use FPU only around vector batches, CBC encrypt stays scalar, CBC/CTR tails are handled in C with 8-block temporary keystream buffers.

Dependencies/integration: [sm4_aesni_avx2_glue.c] reuses the exported common helpers with different batch callbacks. Depends on SM4 core helpers `sm4_expandkey`, `sm4_crypt_block`, and `crypto_inc`.

Risks/study notes: CBC decrypt tail handling walks blocks backwards after batch decryption to preserve chaining, which is subtle but visible. CTR helper has a special last-walk partial-byte tail path guarded by `walk.nbytes == walk.total`, so tail semantics depend on skcipher walk behavior.
