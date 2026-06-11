# Research: sources/bpf-next/arch/x86/crypto/aes-gcm-vaes-avx512.S

Source group: `group-000903-59df2e3c82ea`
Grouped report: `Docs/researches/groups/group-000903-59df2e3c82ea_research.md`

## `sources/bpf-next/arch/x86/crypto/aes-gcm-vaes-avx512.S`
- Purpose: higher-throughput AES-GCM backend for `VAES + VPCLMULQDQ + AVX512BW + AVX512VL + BMI2`, using 512-bit vectors and wider precomputed GHASH power tables.
- Important symbols/config: `NUM_H_POWERS=16`, `OFFSETOF_H_POWERS=320`, trailing padding blocks after `h_powers`, plus `_ghash_mul_step`, `_horizontal_xor`, `_ghash_step_4x`, `_aes_gcm_update`, `_aes_gcm_final`. This version keeps `H^16..H^1` and uses schoolbook GHASH with `vpternlogd` rather than AVX2’s Karatsuba layout.
- Dependencies/integration: same exported function family as AVX2 but with `*_vaes_avx512` names. The C glue aligns the key struct to 64 bytes and registers these implementations only when AVX512 xfeatures and BMI2 are available.
- Implementation role: this is the top-end GCM path, processing 256-byte chunks in the main loop, using masked loads/stores for tails, cached round keys in zmm registers, and broad interleaving of AES and GHASH to exploit port separation on modern CPUs.
- Risks/study notes: this file assumes a lot of ISA surface area at once, so dispatch correctness matters as much as algorithm correctness. Tail handling is simpler than AVX2 because masking replaces many manual partial-load/store tricks, but the precomputed padding contract in the key struct is critical. The comments are unusually strong study material for the GHASH math and the “extra `x^-1` factor” convention.
