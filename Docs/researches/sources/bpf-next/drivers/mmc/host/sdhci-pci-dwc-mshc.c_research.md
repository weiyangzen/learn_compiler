# Research: sources/bpf-next/drivers/mmc/host/sdhci-pci-dwc-mshc.c

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-pci-dwc-mshc.c`
- Purpose: PCI glue for Synopsys DWC_MSHC SDHCI controllers, mainly overriding clock programming for high-speed modes.
- Important symbols: `sdhci_snps_set_clock()` disables vendor software RX tuning, uses vendor pointer register `SDHCI_VENDOR_PTR_R`, and for clocks above 52 MHz drives MMCM registers (`SDHC_MMCM_DIV_REG`, `SDHC_MMCM_CLKFBOUT`) plus `SDHC_CCLK_MMCM_RST`; `sdhci_snps_ops` only overrides clocking and reuses generic SDHCI/PPCI helpers.
- Dependencies/integration: depends on core `sdhci_*` helpers from `sdhci.h` and PCI integration types from `sdhci-pci.h`; exported as `const struct sdhci_pci_fixes sdhci_snps` for device-table binding elsewhere.
- Risks/study notes: high-speed clocking is hard-coded to 100 MHz or “else 200 MHz”, so unsupported intermediate rates would silently map to the 200 MHz path; note the vendor pointer indirection and MMCM side effects when comparing against generic SDHCI clock flow.
