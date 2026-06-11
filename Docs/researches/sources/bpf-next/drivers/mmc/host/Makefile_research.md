# Research: sources/bpf-next/drivers/mmc/host/Makefile

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/host/Makefile`
Purpose: object composition for MMC host drivers and host-side helper libraries. Important symbols/configuration: `obj-$(CONFIG_MMC_SDHCI_UHS2) += sdhci-uhs2.o`, `obj-$(CONFIG_MMC_CQHCI) += cqhci.o`, `obj-$(CONFIG_MMC_HSQ) += mmc_hsq.o`, plus per-driver multi-object groupings like `sdhci-pci-y`, `octeon-mmc-objs`, `sdhci-xenon-driver-y`. Dependencies: directly mirrors Kconfig symbols and shows which features are modular vs built-in, and which objects aggregate helper subcomponents. Integration role: build-system map from configuration to concrete host-driver binaries that the core SD/SDIO layers sit above. Risks: helper symbols such as `MMC_SDHCI_UHS2`, `MMC_CQHCI`, and `MMC_HSQ` are easy to miss if only reading runtime code; object aggregation names reveal coupling that is not obvious from Kconfig alone. Study notes: this file is the quickest way to connect config symbols from `Kconfig` to actual implementation units.
