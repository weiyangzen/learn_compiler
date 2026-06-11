# Research: sources/bpf-next/arch/x86/crypto/sm4-avx.h

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/sm4-avx.h`
Purpose: shared SM4 AVX glue header exposing common C helpers and the assembly-callback type.

Important symbols/configuration: `typedef void (*sm4_crypt_func)(const u32 *rk, u8 *dst, const u8 *src, u8 *iv);` plus declarations for `sm4_avx_ecb_encrypt/decrypt`, `sm4_cbc_encrypt`, `sm4_avx_cbc_decrypt`, and `sm4_avx_ctr_crypt`.

Dependencies/integration: central contract between [sm4_aesni_avx_glue.c] and [sm4_aesni_avx2_glue.c]. Higher-level helpers accept a batch size and callback to select AVX or AVX2 assembly.

Risks/study notes: the callback ABI includes mutable `iv`, so mode helpers and assembly must agree on IV update ownership.
