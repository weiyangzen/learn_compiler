# Research: sources/bpf-next/arch/powerpc/crypto/aes_xts.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/crypto/aes_xts.c`
Purpose: VMX/VSX-accelerated AES-XTS for Power8 with fallback. Key symbols: `p8_aes_xts_ctx`, setkey validation through `xts_verify_key()`, `p8_aes_xts_crypt()`, `p8_aes_xts_alg`. Dependencies: tweak/encrypt/decrypt assembly helpers, skcipher walk, fallback `xts(aes)`. Role: installs accelerated XTS for aligned/full-block requests and falls back for non-SIMD or ciphertext-stealing cases. Risks/study: unlike the SPE XTS code, this file refuses non-block-multiple requests in the fast path and depends on fallback behavior for those edge cases.
