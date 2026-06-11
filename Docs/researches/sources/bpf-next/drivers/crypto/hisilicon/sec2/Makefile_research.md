# Research: sources/bpf-next/drivers/crypto/hisilicon/sec2/Makefile

Source group: `group-001235-950dd80d8d7a`
Grouped report: `Docs/researches/groups/group-001235-950dd80d8d7a_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/sec2/Makefile`
- Purpose: Kbuild definition for the second-generation HiSilicon SEC driver.
- Important configuration: `obj-$(CONFIG_CRYPTO_DEV_HISI_SEC2) += hisi_sec2.o` and `hisi_sec2-objs = sec_main.o sec_crypto.o` show the module is split into device-management and crypto-operation sources.
- Integration role: establishes the build unit for the QM-based SEC2 implementation.
- Risks: none in logic; it indicates this generation is structurally separate from the legacy platform SEC driver.
- Study notes: useful as an entry point for locating SEC2 implementation files.
