# Research: sources/bpf-next/lib/crypto/x86/gf128hash.h

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/gf128hash.h`
- Purpose: x86 dispatch and key-preparation layer for GHASH and POLYVAL using PCLMULQDQ and optional AVX.
- Important symbols/config: static keys `have_pclmul`, `have_pclmul_avx`; declarations for `polyval_mul_pclmul`, `polyval_mul_pclmul_avx`, `ghash_blocks_pclmul`, `polyval_blocks_pclmul_avx`; wrappers `polyval_preparekey_arch`, `ghash_mul_arch`, `polyval_mul_arch`, `ghash_blocks_arch`, `polyval_blocks_arch`, `gf128hash_mod_init_arch`.
- Dependencies: FPU API, x86 CPU features, generic `polyval_*` and `ghash_*` helpers, `irq_fpu_usable()`.
- Integration role: prepares precomputed `h_powers`, dispatches single-block multiply and multi-block processing, and chunks block loops at 4 KiB for rescheduling.
- Risks/study notes: AVX use is gated only by `X86_FEATURE_AVX` in visible code, not by explicit `cpu_has_xfeatures()` as in some neighboring files. That may be deliberate if higher-level enablement guarantees state support, but it is a good point to verify in surrounding code.
