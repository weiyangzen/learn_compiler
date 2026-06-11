# Research: sources/bpf-next/arch/powerpc/crypto/aes-gcm-p10-glue.c

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/crypto/aes-gcm-p10-glue.c`
Purpose: Linux Crypto API glue for stitched AES-GCM on Power10+ little-endian PPC64. Key symbols: `p10_aes_gcm_ctx`, `gcm_ctx`, `Hash_ctx`, `vsx_begin/end`, `p10_aes_gcm_crypt()`, RFC4106 wrappers, `gcm_aes_algs[]`, `p10_init()/p10_exit()`. Dependencies: VSX enablement, Power10 assembly entry points (`aes_p10_*`, `gcm_*`), Crypto API scatterwalk/walk helpers, CPU feature detection. Role: manages key setup, AAD hashing, IV/tag handling, scatter-gather traversal, fallback registration through `simd_register_aeads_compat()`, and exports internal AEAD algorithms. Risks/study: careful SIMD/preemption handling is required; tag verification zeroes only the computed tag buffer on mismatch, and all logic assumes the assembly routines preserve the documented context layout offsets.
