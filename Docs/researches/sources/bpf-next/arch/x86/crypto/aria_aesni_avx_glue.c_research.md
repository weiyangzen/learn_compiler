# Research: sources/bpf-next/arch/x86/crypto/aria_aesni_avx_glue.c

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/aria_aesni_avx_glue.c`
Purpose: Linux skcipher glue for the 16-way AVX/AES-NI ARIA backend, again with optional GFNI dispatch.

Important symbols/configuration: `struct aria_avx_request_ctx` stores a 16-way keystream buffer. ECB only uses 16-way then scalar fallback. CTR advertises `walksize = 16 * ARIA_BLOCK_SIZE`, unlike the AVX2/AVX512 drivers which use large reqsize flags and larger buffers.

Dependencies: Same crypto API pieces as the AVX2 glue, but only AVX/YMM and AES are required.

Integration role: Registers lower-priority `ecb-aria-avx` / `ctr-aria-avx` algorithms (priority 400), serving as the SIMD fallback when AVX2/AVX512 backends are unavailable.

Risks: Function-pointer initialization is narrower here; only 16-way slots are populated. Since CTR uses the same scalar fallback pattern as AVX2, mismatch between assembly keystream semantics and walker expectations would affect both modules.

Study notes: This file is a simpler version of the AVX2 glue and useful as the baseline for comparing how the backend hierarchy widens.
