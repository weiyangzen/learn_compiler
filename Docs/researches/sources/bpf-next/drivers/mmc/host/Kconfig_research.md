# Research: sources/bpf-next/drivers/mmc/host/Kconfig

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/host/Kconfig`
Purpose: Kconfig menu for MMC/SD/SDIO host controller drivers and related host-side infrastructure such as CQHCI, HSQ, and UHS2-on-SDHCI. Important symbols/configuration: `MMC_DEBUG`, `MMC_SDHCI`, `MMC_SDHCI_UHS2`, `MMC_CQHCI`, `MMC_HSQ`, and many controller-specific `MMC_*` tristates with dependency/select relationships. Dependencies: expresses build-time relationships among architectures, OF/ACPI/PCI, DMA, CQHCI, and helper symbols like `MMC_SDHCI_IO_ACCESSORS`. Integration role: determines which host drivers and support libraries from `drivers/mmc/host/Makefile` are built, which directly shapes which capabilities the core files can exercise at runtime. Risks: many symbols `select` helper/config features, so enabling one host driver can implicitly pull in queueing/UHS2/crypto infrastructure; some defaults are architecture-conditional. Study notes: for this subset, note especially `MMC_SDHCI_UHS2`, `MMC_CQHCI`, and `MMC_HSQ`, because `sd.c` conditionally enables CQE/HSQ paths when host support is present.
