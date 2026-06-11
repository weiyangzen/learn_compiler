# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_ccamisc.c

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_ccamisc.c`
Purpose: CCA helper implementation for s390 `zcrypt`/`pkey`, covering token validation, CPRB buffer setup, AES/ECC secure key generation/import/export, adapter facility queries, and APQN discovery. Important symbols: `alloc_and_prep_cprbmem`, `prep_xcrb`, `cca_genseckey`, `cca_clr2seckey`, `cca_sec2protkey`, `cca_gencipherkey`, `_ip_cprb_helper`, `cca_clr2cipherkey`, `cca_cipher2protkey`, `cca_ecc2protkey`, `cca_query_crypto_facility`, `cca_get_info`, `cca_findcard2`, plus the `aes_cipher_key_skeleton` and fixed pool/status sizing macros. Dependencies/integration: sends CCA CPRBs through `zcrypt_send_cprb`, relies on token layouts from `zcrypt_ccamisc.h`, queue status helpers from `zcrypt_api.h`/`ap_bus.h`, and publishes all major helpers via `EXPORT_SYMBOL`. Risks/study notes: reply parsing is heavily layout- and offset-dependent, several paths trust firmware-reported lengths before field access, APQN scan storage is hard-capped at 128x128 queues, and `cca_get_info` decodes `STATICSA/STATICSB` by fixed offsets that are effectively protocol ABI.
