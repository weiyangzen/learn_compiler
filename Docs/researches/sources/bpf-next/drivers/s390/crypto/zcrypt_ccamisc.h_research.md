# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_ccamisc.h

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_ccamisc.h`
Purpose: public CCA misc interface and on-wire/in-memory token definitions shared by the driver and pkey consumers. Important symbols/configuration: token type/version constants, `MAXCCAVLSCTOKENSIZE`, packed structs `keytoken_header`, `secaeskeytoken`, `cipherkeytoken`, `eccprivkeytoken`, export-flag bits `KMF1_*`, `AES_MK_SET`/`APKA_MK_SET`, and `struct cca_info`. Dependencies/integration: includes `asm/zcrypt.h`, `asm/pkey.h`, `zcrypt_api.h`; function prototypes expose the implementation from `zcrypt_ccamisc.c` to the wider crypto stack. Risks/study notes: these packed structs are ABI-critical and encode device token layouts directly; any field drift breaks validation/parsing, and the header’s APIs using `debug_info_t` depend on that type being visible before inclusion.
