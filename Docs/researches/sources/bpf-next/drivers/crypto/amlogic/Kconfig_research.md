# Research: sources/bpf-next/drivers/crypto/amlogic/Kconfig

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/amlogic/Kconfig`
Purpose: Kconfig for the Amlogic GXL crypto driver and its optional debug stats. Important configuration: `CRYPTO_DEV_AMLOGIC_GXL` depends on `HAS_IOMEM`, selects `CRYPTO_ENGINE`, `CRYPTO_SKCIPHER`, ECB/CBC, and AES; `CRYPTO_DEV_AMLOGIC_GXL_DEBUG` requires `DEBUG_FS` and enables `/sys/kernel/debug/gxl-crypto/stats`. Integration/study notes: the help text makes clear this driver is AES-only and skcipher-only.
