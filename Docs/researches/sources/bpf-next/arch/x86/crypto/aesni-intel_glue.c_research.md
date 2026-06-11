# Research: sources/bpf-next/arch/x86/crypto/aesni-intel_glue.c

Source group: `group-000903-59df2e3c82ea`
Grouped report: `Docs/researches/groups/group-000903-59df2e3c82ea_research.md`

## `sources/bpf-next/arch/x86/crypto/aesni-intel_glue.c`
- Purpose: kernel crypto glue for AES-NI/VAES implementations. It owns algorithm registration, context alignment, scatterlist walking, SIMD enter/exit, feature gating, and the high-level GCM/XTS request flows.
- Important symbols/config: `aesni_xts_ctx`, `aes_gcm_key_*` structs, `FLAG_{RFC4106,ENC,AVX,VAES_AVX2,VAES_AVX512}`, `aes_gcm_key_get()`, `aes_gcm_update()`, `gcm_setkey()`, `gcm_crypt()`, `DEFINE_AVX_SKCIPHER_ALGS`, and `DEFINE_GCM_ALGS`. Static assertions pin the C struct layouts to the assembly `OFFSETOF_*` constants.
- Dependencies/integration: depends on Linux crypto internals (`skcipher_walk`, `scatterwalk`, `crypto_aead`, `crypto_simd_usable`, `kernel_fpu_begin/end`) and declares all assembly entry points from the AES-NI, AVX, VAES-AVX2, and VAES-AVX512 backends.
- Implementation role: bridges generic kernel requests to the best available backend. It also contains the non-SIMD GCM precompute fallback in C, plus CPU-feature-driven registration that prefers AVX512 unless `X86_FEATURE_PREFER_YMM` lowers its priority.
- Risks/study notes: offset coupling is explicit and critical. `gcm_crypt()` is the main orchestration path to study because it shows the exact contract the assembly expects: counter format, segment alignment, buffering rules, and final tag handling. Performance-sensitive design choices are visible everywhere: avoiding indirect calls, keeping GCM helper branches compile-time-optimizable via flags, and minimizing FPU section churn.
