# Research: sources/bpf-next/drivers/crypto/hisilicon/sec/Makefile

Source group: `group-001235-950dd80d8d7a`
Grouped report: `Docs/researches/groups/group-001235-950dd80d8d7a_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/sec/Makefile`
- Purpose: Kbuild glue for the first-generation HiSilicon SEC driver.
- Important configuration: `obj-$(CONFIG_CRYPTO_DEV_HISI_SEC) += hisi_sec.o` enables the module/object when the kernel config is set; `hisi_sec-y = sec_algs.o sec_drv.o` links algorithm registration and platform-driver logic into one object.
- Integration role: this file defines the build boundary for the legacy SEC implementation.
- Risks: none in logic, but object composition shows `sec_algs.c` depends on symbols exported by `sec_drv.c`.
- Study notes: useful for identifying the minimal source set for the `CONFIG_CRYPTO_DEV_HISI_SEC` driver.
