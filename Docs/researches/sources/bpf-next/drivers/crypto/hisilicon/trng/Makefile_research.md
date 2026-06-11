# Research: sources/bpf-next/drivers/crypto/hisilicon/trng/Makefile

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/trng/Makefile`
Purpose: build glue for the HiSilicon TRNG v2 driver.

Important symbols/configuration: `obj-$(CONFIG_CRYPTO_DEV_HISI_TRNG) += hisi-trng-v2.o` and `hisi-trng-v2-objs = trng.o` mean the feature is a single-object platform driver controlled entirely by `CONFIG_CRYPTO_DEV_HISI_TRNG`.

Dependencies: Kbuild only.

Integration role: turns `trng.c` into the module/built-in object exported under the `hisi-trng-v2` name.

Risks: none in logic here; it is purely build wiring.

Study notes: useful mainly to confirm there are no split implementation files or test objects for this driver.
