# Research: sources/bpf-next/lib/crypto/x86/chacha.h

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/chacha.h`
- Purpose: x86 dispatch/orchestration layer for ChaCha and HChaCha.
- Important symbols/config: static keys `chacha_use_simd`, `chacha_use_avx2`, `chacha_use_avx512vl`; helpers `chacha_advance`, `chacha_dosimd`, `hchacha_block_arch`, `chacha_crypt_arch`, `chacha_mod_init_arch`.
- Dependencies: SIMD/FPU APIs, x86 feature probes, generic `chacha_crypt_generic`/`hchacha_block_generic`, and all assembly entry points declared here.
- Integration role: selects widest usable backend, breaks long work into `SZ_4K` chunks, updates `state->x[12]` block counter after each vector call, and falls back to generic code for very short inputs or no SIMD.
- Risks/study notes: `chacha_advance()` rounds partial lengths up to the number of blocks consumed, so counter advancement intentionally accounts for partial final blocks. The dispatch ladder prefers AVX512VL, then AVX2, then SSSE3; HChaCha only uses SSSE3 when SIMD is enabled.
