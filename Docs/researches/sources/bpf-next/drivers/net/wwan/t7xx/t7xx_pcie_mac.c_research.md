# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_pcie_mac.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_pcie_mac.c`
- Purpose: Low-level PCIe MAC programming: ATR address-translation setup, global interrupt enable/disable, MSI-X mask/status operations, and IRQ-count programming.
- Important symbols: `t7xx_pcie_mac_atr_init()` programs RC-to-device register and EP-to-host DMA windows; `t7xx_pcie_mac_clear_int()/set_int()/clear_int_status()` manipulate MSI-X mask/status registers; `t7xx_pcie_set_mac_msix_cfg()` encodes vector count.
- Dependencies/integration: Consumes register definitions from `t7xx_reg.h` and device context from `t7xx_pci.h`; called during probe, resume, reprobe, and interrupt init.
- Risks: ATR setup is alignment-sensitive and uses raw hardware encoding (`atr_size = __ffs64(size) - 1`), so register constants and region sizes must remain power-of-two correct. Transparent DMA mappings for EP access are hardware-specific assumptions.
- Study notes: This file is the boundary where Linux PCI resources become modem-visible physical windows.
