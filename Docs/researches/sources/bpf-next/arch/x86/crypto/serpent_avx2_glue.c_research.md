# Research: sources/bpf-next/arch/x86/crypto/serpent_avx2_glue.c

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/serpent_avx2_glue.c`
Purpose: registers the highest-priority Serpent skcipher implementation in this subset, combining AVX2 16-way, AVX 8-way, and scalar fallback paths.

Important symbols/configuration: `SERPENT_AVX2_PARALLEL_BLOCKS=16`; priority 600; `ecb_encrypt/decrypt()` try 16-way AVX2, then 8-way AVX, then scalar; `cbc_decrypt()` follows the same tiering. `serpent_avx2_init()` requires `AVX2`, `OSXSAVE`, and usable SSE/YMM xstate.

Dependencies/integration: depends on [serpent-avx.h] for 8-way fallback prototypes and on [ecb_cbc_helpers.h] for walk/FPU logic. Assembly entry points are declared locally for 16-way AVX2.

Risks/study notes: the walk macro is initialized with `SERPENT_PARALLEL_BLOCKS` (8) as the FPU threshold, so AVX state can be entered even for requests that only reach the 8-way fallback. Priority layering suggests intended precedence: AVX2 over AVX over SSE2.
