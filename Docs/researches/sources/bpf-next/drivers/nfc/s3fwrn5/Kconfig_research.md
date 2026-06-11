# Research: sources/bpf-next/drivers/nfc/s3fwrn5/Kconfig

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/s3fwrn5/Kconfig`
Purpose: Kconfig entry points for Samsung S3FWRN5 core and transport drivers.

Important symbols/configuration: `NFC_S3FWRN5` is transport-agnostic core, `NFC_S3FWRN5_I2C` depends on `NFC_NCI && I2C`, `NFC_S3FWRN82_UART` depends on `NFC_NCI && SERIAL_DEV_BUS`; core selects `CRYPTO_LIB_SHA1` for firmware hashing.

Dependencies/integration: transport configs `select NFC_S3FWRN5`, so core logic is shared by I2C and UART frontends.

Risks/study notes: no default for UART, explicit `default n` only on I2C. Build coverage depends on matching bus stack and NCI core enablement.
