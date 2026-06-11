# Research: sources/bpf-next/arch/powerpc/crypto/aes_cbc.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/crypto/aes_cbc.c`
Purpose: VMX/VSX-accelerated AES-CBC implementation for Power8 with fallback. Key symbols: `p8_aes_cbc_ctx`, init/exit/setkey, `p8_aes_cbc_crypt()`, exported `p8_aes_cbc_alg`. Dependencies: `aesp8-ppc.h` assembly helpers, Crypto API skcipher walk, `crypto_simd_usable()`, fallback `cbc(aes)` allocation. Role: provides high-priority accelerated CBC while deferring to fallback when SIMD use is unsafe. Risks/study: key setup reports `-EINVAL` for any assembly or fallback error, collapsing error detail.
