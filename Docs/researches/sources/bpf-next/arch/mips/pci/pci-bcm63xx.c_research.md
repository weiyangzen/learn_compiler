# Research: sources/bpf-next/arch/mips/pci/pci-bcm63xx.c

Source group: `group-000796-817565307148`
Grouped report: `Docs/researches/groups/group-000796-817565307148_research.md`

## `sources/bpf-next/arch/mips/pci/pci-bcm63xx.c`
Purpose: BCM63xx host bridge bring-up for legacy PCI, optional CardBus, and PCIe, selected by CPU ID in `bcm63xx_pci_init()` and gated by runtime `bcm63xx_pci_enabled`. Key symbols: `bcm63xx_controller`, `bcm63xx_cb_controller`, `bcm63xx_pcie_controller`, low-level config helpers `bcm63xx_int_cfg_readl/writel()`, and per-bus init paths `bcm63xx_register_pci()` / `bcm63xx_register_pcie()`. Dependencies: Broadcom SoC register helpers from `bcm63xx_*`, clock/reset APIs, and external `pci_ops` from `ops-bcm63xx.c`; integrates by registering `pci_controller`s with arch PCI core. Risks/study notes: legacy PCI config cycles are tunneled through a 4-byte remapped I/O window and the file explicitly notes this is SMP-unsafe; init is highly SoC-revision-sensitive, includes RAM-size quirks for BCM6348, and reserves/repurposes shared PCI/CardBus I/O windows dynamically.
