# Research: sources/bpf-next/drivers/crypto/aspeed/Kconfig

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/aspeed/Kconfig`
Purpose: Kconfig for the Aspeed crypto subsystem, covering the shared driver, HACE hash, HACE symmetric crypto, and ACRY RSA engine. Important configuration: `CRYPTO_DEV_ASPEED` selects `CRYPTO_ENGINE`; `CRYPTO_DEV_ASPEED_HACE_HASH` selects SHA1/SHA256/SHA512/HMAC; `CRYPTO_DEV_ASPEED_HACE_CRYPTO` selects AES/DES and ECB/CBC/CTR; `CRYPTO_DEV_ASPEED_ACRY` selects RSA. Integration/study notes: this file shows the Aspeed codebase is multi-function and modular even though the implementation files are not part of this work item.
