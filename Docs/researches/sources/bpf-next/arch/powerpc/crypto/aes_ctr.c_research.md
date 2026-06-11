# Research: sources/bpf-next/arch/powerpc/crypto/aes_ctr.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/crypto/aes_ctr.c`
Purpose: VMX/VSX-accelerated AES-CTR for Power8 with fallback. Key symbols: `p8_aes_ctr_ctx`, `p8_aes_ctr_final()`, `p8_aes_ctr_crypt()`, `p8_aes_ctr_alg`. Dependencies: Power8 assembly helpers, skcipher walk, fallback `ctr(aes)`. Role: encrypts full blocks in batches with SIMD and handles a final partial block in C using one encrypted counter block. Risks/study: incrementing the IV after batch processing is manual and must stay aligned with the assembly helper’s block count behavior.
