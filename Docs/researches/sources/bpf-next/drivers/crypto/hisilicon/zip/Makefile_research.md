# Research: sources/bpf-next/drivers/crypto/hisilicon/zip/Makefile

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/zip/Makefile`
Purpose: build glue for the HiSilicon ZIP accelerator driver stack.

Important symbols/configuration: `obj-$(CONFIG_CRYPTO_DEV_HISI_ZIP) += hisi_zip.o` and `hisi_zip-objs = zip_main.o zip_crypto.o dae_main.o` show the module is composed of PCI/QM control, crypto bindings, and optional DAE support.

Dependencies: Kbuild only.

Integration role: confirms `dae_main.c` is linked into the ZIP module, not a separate module.

Risks: none in logic here.

Study notes: use this to understand file ownership: `zip_main.c` is device management, `zip_crypto.c` is crypto API offload, `dae_main.c` is auxiliary engine support.
