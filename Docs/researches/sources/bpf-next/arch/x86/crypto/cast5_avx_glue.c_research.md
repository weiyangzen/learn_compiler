# Research: sources/bpf-next/arch/x86/crypto/cast5_avx_glue.c

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/cast5_avx_glue.c`
Purpose: registers AVX-backed `ecb(cast5)` and `cbc(cast5)` skcipher implementations and routes bulk work to 16-way assembly helpers, with scalar fallbacks for leftovers.

Important symbols/configuration: `CAST5_PARALLEL_BLOCKS=16`; `cast5_setkey_skcipher()` forwards to `cast5_setkey`; `ecb_encrypt/decrypt()` and `cbc_decrypt()` use `ECB_*`/`CBC_*` helper macros, while CBC encrypt stays scalar via `__cast5_encrypt`. `cast5_init()` gates module load on `cpu_has_xfeatures(XFEATURE_MASK_SSE | XFEATURE_MASK_YMM)` and registers `cast5_algs` at priority 200.

Dependencies/integration: depends on `<crypto/cast5.h>` for context/key sizes and on [ecb_cbc_helpers.h] for walking/FPU bracketing. The three `asmlinkage` AVX entry points are the ABI boundary to assembly.

Risks/study notes: AVX is only used for sufficiently large requests; small tails drop to scalar. CBC decrypt correctness relies heavily on the helper macro’s in-place handling and IV update rules.
