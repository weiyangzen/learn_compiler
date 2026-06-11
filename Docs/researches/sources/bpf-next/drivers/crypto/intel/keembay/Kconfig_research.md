# Research: sources/bpf-next/drivers/crypto/intel/keembay/Kconfig

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/keembay/Kconfig`
Purpose: Kconfig for Intel Keem Bay OCS crypto blocks: AES/SM4, ECC, and HCU hashing.

Important symbols/configuration:
- `CRYPTO_DEV_KEEMBAY_OCS_AES_SM4`: main AES/SM4 accelerator, selects `CRYPTO_SKCIPHER`, `CRYPTO_AEAD`, `CRYPTO_ENGINE`.
- Optional mode toggles:
  - `CRYPTO_DEV_KEEMBAY_OCS_AES_SM4_ECB`
  - `CRYPTO_DEV_KEEMBAY_OCS_AES_SM4_CTS`
- `CRYPTO_DEV_KEEMBAY_OCS_ECC`: ECDH-256/ECDH-384 accelerator.
- `CRYPTO_DEV_KEEMBAY_OCS_HCU`: hash/HMAC accelerator.
- Optional `CRYPTO_DEV_KEEMBAY_OCS_HCU_HMAC_SHA224`.

Dependencies:
- Mostly `ARCH_KEEMBAY || COMPILE_TEST`, `HAS_IOMEM`, and `OF`.
- All runtime drivers are crypto-engine based.

Integration role:
- Controls which source objects and algorithm families are built and exposed.

Risks:
- Optional ECB/CTS support is deliberately separated because the help text discourages their use.

Study notes:
- The Kconfig is explicit about algorithm coverage and security caveats.
