# Research: sources/bpf-next/drivers/spi/spi-amd-pci.c

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/spi-amd-pci.c`
- Purpose: PCI transport shim for AMD HID2 SPI hardware, locating the controller’s MMIO window from LPC bridge PCI config space and delegating the rest to shared AMD SPI logic.
- Important symbols: `AMD_PCI_DEVICE_ID_LPC_BRIDGE`, base-address config register `0xA0`, offset `AMD_HID2_PCI_BAR_OFFSET`, and `amd_spi_pci_probe()`.
- Dependencies: PCI core, shared `spi-amd.h`, and common probe helper `amd_spi_probe_common()`.
- Integration role: one of the build outputs under `CONFIG_SPI_AMD`; it creates a `spi_controller`, marks it as `AMD_HID2_SPI`, sets `bus_num = 2`, and reuses the generic implementation.
- Risks: base address is computed manually from PCI config bits instead of BAR resources, so correctness depends on platform-specific register semantics. No explicit `pci_enable_device()` path is visible in this snippet.
- Study notes: this file is intentionally thin; nearly all protocol/controller behavior lives in `spi-amd.c`.
