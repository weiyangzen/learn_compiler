# Research: sources/bpf-next/arch/x86/crypto/camellia_aesni_avx_glue.c

Source group: `group-000904-3a03a8a3d1f1`
Grouped report: `Docs/researches/groups/group-000904-3a03a8a3d1f1_research.md`

## `sources/bpf-next/arch/x86/crypto/camellia_aesni_avx_glue.c`
Purpose: Crypto API glue for AVX/AES-NI Camellia 16-way backends.

Important symbols/configuration: Exports 16-way assembly symbols, registers `ecb-camellia-aesni` / `cbc-camellia-aesni` at priority 400, and uses fallback order 16-way, 2-way, scalar for ECB and CBC decrypt.

Dependencies: `camellia.h`, `ecb_cbc_helpers.h`, x86 feature checks for AVX/AES/OSXSAVE.

Integration role: Mid-tier SIMD Camellia provider below the AVX2 module.

Risks: Like the AVX2 glue, CBC encrypt remains scalar. Exported symbols make this module a provider for other in-kernel code, so its ABI matters beyond local registration.

Study notes: Mostly identical to the AVX2 glue minus the 32-way tier and associated CPU check.
