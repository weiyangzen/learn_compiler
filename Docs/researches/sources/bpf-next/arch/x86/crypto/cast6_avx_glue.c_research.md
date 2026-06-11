# Research: sources/bpf-next/arch/x86/crypto/cast6_avx_glue.c

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/cast6_avx_glue.c`
Purpose: crypto API glue for AVX CAST6 ECB/CBC, dispatching to 8-way assembly for bulk work.

Important symbols/configuration: `CAST6_PARALLEL_BLOCKS=8`; `cast6_setkey_skcipher()` forwards to `cast6_setkey`; ECB and CBC decrypt use vector helpers first and scalar `__cast6_*` fallbacks second. `cast6_algs` registers `ecb-cast6-avx` and `cbc-cast6-avx` at priority 200.

Dependencies/integration: uses [ecb_cbc_helpers.h] for request walking and FPU management; assembly ABI is `cast6_ecb_enc_8way`, `cast6_ecb_dec_8way`, `cast6_cbc_dec_8way`. Depends on `<crypto/cast6.h>` for block/key sizes and context size.

Risks/study notes: CBC encrypt remains scalar, so performance gains are asymmetric. Feature gating is AVX/YMM-state based, not just CPUID AVX bit checks.
