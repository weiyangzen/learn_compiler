# Research: sources/bpf-next/drivers/crypto/hisilicon/Kconfig

Source group: `group-001234-f2f631e2896f`
Grouped report: `Docs/researches/groups/group-001234-f2f631e2896f_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/Kconfig`
- Purpose: Kconfig menu for HiSilicon crypto accelerators under `drivers/crypto/hisilicon`.
- Important symbols/config:
  - `CRYPTO_DEV_HISI_SEC`, `CRYPTO_DEV_HISI_SEC2`, `CRYPTO_DEV_HISI_QM`, `CRYPTO_DEV_HISI_ZIP`, `CRYPTO_DEV_HISI_HPRE`, `CRYPTO_DEV_HISI_TRNG`.
  - `SEC2`, `ZIP`, and `HPRE` all depend on `PCI_MSI`, `ACPI`, and `UACCE || UACCE=n`; `HPRE` also selects `CRYPTO_DH`, `CRYPTO_RSA`, `CRYPTO_ECDH`.
- Dependencies:
  - Architecture gating is mostly `ARM64` with `COMPILE_TEST` escape hatches.
  - `CRYPTO_DEV_HISI_QM` is the common queue-manager layer selected by SEC2/ZIP/HPRE.
- Integration role:
  - This file controls which subdirectories and common objects get built, and it documents expected module names (`hisi_sec`, etc.).
- Risks:
  - Feature availability is fragmented by platform constraints (`ACPI`, `PCI_MSI`, `UACCE`, endian restrictions), so build/test matrices matter.
  - `CRYPTO_DEV_HISI_QM` is invisible/tristate-only infrastructure; consumers must select it correctly.
- Study notes:
  - HPRE support is intentionally tied to the kernel crypto asymmetric APIs via Kconfig `select`s; that helps explain why `hpre_crypto.c` registers RSA/DH/ECDH only when this symbol is enabled.
