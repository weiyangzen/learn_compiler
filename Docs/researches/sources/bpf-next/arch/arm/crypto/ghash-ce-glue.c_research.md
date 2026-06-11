# Research: sources/bpf-next/arch/arm/crypto/ghash-ce-glue.c

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/crypto/ghash-ce-glue.c`
Purpose: AEAD CryptoAPI implementation for AES-GCM and RFC4106 GCM using PMULL/AES-CE assembly.

Important symbols/configuration: `struct gcm_key` contains precomputed GHASH powers `h[4][2]`, AES round keys, rounds, and optional RFC4106 nonce. `gcm_aes_setkey()` derives `H = E(K,0)` and precomputes reflected multiples with `gf128mul_lle()`. Main flows are `gcm_encrypt()`/`gcm_decrypt()`, with `gcm_update_mac()` and `gcm_calculate_auth_mac()` handling AAD/partial GHASH.

Dependencies/integration: Uses AES library key prep, scatterwalk/skcipher walk helpers, NEON critical sections, PMULL feature gating (`HWCAP_NEON` and `HWCAP2_PMULL`), and registers AEADs `gcm(aes)` and `rfc4106(gcm(aes))` at priority `400`.

Risks/study notes: The code interleaves assembly fast paths with C-managed walk/tail handling and tag verification. RFC4106 handling subtracts the explicit IV length from associated data. Authentication failure returns `-EBADMSG` after constant-time-ish assembly comparison logic.
