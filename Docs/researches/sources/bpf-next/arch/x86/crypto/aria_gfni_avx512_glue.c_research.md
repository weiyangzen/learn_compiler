# Research: sources/bpf-next/arch/x86/crypto/aria_gfni_avx512_glue.c

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/aria_gfni_avx512_glue.c`
Purpose: Linux skcipher glue for the AVX512/GFNI 64-way ARIA backend.

Important symbols/configuration: `struct aria_avx512_request_ctx` allocates a 64-way keystream buffer. ECB and CTR consume data in 64-way, 32-way, 16-way, then scalar tiers through `aria_ops`. Init requires `AVX`, `AVX2`, `AVX512F`, `AVX512VL`, `GFNI`, and `OSXSAVE`, and checks `XFEATURE_MASK_AVX512` in addition to SSE/YMM.

Dependencies: Same crypto API helpers, plus the AVX/GFNI assembly tiers declared in `aria-avx.h`.

Integration role: Highest-priority ARIA skcipher registration in this subset (`cra_priority = 600`). It composes the full ARIA SIMD stack by filling 16/32/64-way ops all at once.

Risks: The module hard-requires GFNI, so systems with AVX512 but no GFNI fall back entirely to lower modules. CTR request context is large; callers depend on `CRYPTO_ALG_SKCIPHER_REQSIZE_LARGE`.

Study notes: This file shows the intended backend ladder most clearly: 64-way AVX512 first, then reuse of the GFNI AVX2 and AVX implementations for residual work.
