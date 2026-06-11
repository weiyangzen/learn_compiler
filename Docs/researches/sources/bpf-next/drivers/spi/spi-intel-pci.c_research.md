# Research: sources/bpf-next/drivers/spi/spi-intel-pci.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-intel-pci.c`
- Purpose: PCI transport wrapper for the Intel SPI flash core driver.
- Important symbols/config: `intel_spi_pci_set_writeable()` toggles the PCI BCR `WPD` bit to try to disable write protection; boardinfo variants (`bxt_info`, `cnl_info`) select controller family.
- Dependencies/integration: obtains MMIO BAR 0 via `pcim_iomap_region()`, duplicates `intel_spi_boardinfo`, sets `info->data = pdev`, and delegates all real logic to `intel_spi_probe()`.
- Risks: write-enable success depends on platform firmware allowing BCR writes; ID table mixes BXT/CNL families entirely through static `driver_data`.
- Study notes: thin glue layer; the only hardware-specific behavior here is the BCR write-protect override attempt.
