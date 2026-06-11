# Research: sources/bpf-next/arch/x86/crypto/aes-xts-avx-x86_64.S

Source group: `group-000903-59df2e3c82ea`
Grouped report: `Docs/researches/groups/group-000903-59df2e3c82ea_research.md`

## `sources/bpf-next/arch/x86/crypto/aes-xts-avx-x86_64.S`
- Purpose: macro-generated AES-XTS implementations for three SIMD tiers: `AES-NI+AVX` (`VL=16`), `VAES+VPCLMULQDQ+AVX2` (`VL=32`), and `VAES+VPCLMULQDQ+AVX512BW+AVX512VL+BMI2` (`VL=64`).
- Important symbols/config: `.Lgf_poly` for tweak multiplication in `GF(2^128)`, tweak-generation helpers (`_next_tweak`, `_next_tweakvec`, `_tweak_step_*`), round-key setup (`_setup_round_keys`), and the main `_aes_xts_crypt` macro instantiated into `aes_xts_encrypt_*` / `aes_xts_decrypt_*` variants plus `aes_xts_encrypt_iv`.
- Dependencies/integration: includes `<linux/linkage.h>` and `<linux/cfi_types.h>`. The exported entry points are consumed by the glue layer, which selects them by CPU capability and uses `aes_xts_encrypt_iv` to derive the first tweak from the tweak key.
- Implementation role: centralizes XTS logic once, then specializes by vector width and register file size. It handles bulk sector-style workloads, incremental continuation via in-place tweak update, and ciphertext stealing for final partial blocks.
- Risks/study notes: the most delicate logic is CTS, especially decryption where the last full block is deliberately excluded from the main loop so the last two tweaks can be applied in reversed order. Round-key rebasing is also subtle: it shrinks instruction encodings and supports AES-128/192/256 with one code shape, but ties the code tightly to the `crypto_aes_ctx` memory layout.
