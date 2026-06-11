# Research: sources/bpf-next/arch/x86/crypto/aes-ctr-avx-x86_64.S

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/crypto/aes-ctr-avx-x86_64.S`
Purpose: vectorized x86_64 AES-CTR and AES-XCTR implementations for three ISA tiers: AES-NI+AVX, VAES+AVX2, and VAES+AVX512BW/VL+BMI2.

Important symbols/configuration: macro-generated functions `aes_ctr64_crypt_aesni_avx`, `aes_xctr_crypt_aesni_avx`, `aes_ctr64_crypt_vaes_avx2`, `aes_xctr_crypt_vaes_avx2`, `aes_ctr64_crypt_vaes_avx512`, and `aes_xctr_crypt_vaes_avx512`; vector-length parameterization via `VL`; partial tail helpers; counter-preparation macros; and AES round loops.

Dependencies: AES/VAES ISA, AVX/AVX2/AVX512 register semantics, the `crypto_aes_ctx` round-key layout, and Linux linkage/CFI macros.

Integration role: optimized leaf implementation likely called from the AES-NI glue/backend for CTR/XCTR modes when CPU features permit.

Risks: the code intentionally leaves some counter management to callers for regular CTR, including carry handling across the low 64 bits. ABI assumptions about key layout and “final call may be partial” semantics are central.

Study notes: the comments are unusually strong and define both algorithmic contract and caller obligations. Focus on `_aes_ctr_crypt` and how it specializes across vector widths.
