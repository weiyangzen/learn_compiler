# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/pci.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/pci.c`
Purpose: PCIe transport driver for MT7925E covering probe/remove, MMIO register remapping, DMA queue setup, IRQ wiring, and suspend/resume.

Important symbols/configuration: PCI IDs `0x7925` and `0x0717`; module param `disable_aspm`; custom MMIO remap path via `__mt7925_reg_addr`, `mt7925_reg_map_l1/l2`; `mt7925_dma_init` allocates band0, MCU WM, firmware-download TX rings plus MCU/data RX rings. Probe installs `mt76_driver_ops`, `mt792x_hif_ops`, and `mt792x_irq_map`.

Dependencies/integration: depends on shared mt76 DMA helpers, mt792x PM/reset helpers, MAC/MCU entry points from other MT7925 files, and shared PCI bus ops. It is the glue that adapts generic `mt792x_dev` to PCIe transport specifics and hands off higher-level registration to `mt7925_register_device()`.

Risks/study notes: suspend/resume sequencing is delicate: it waits for HIF idle/resume events, disables NAPI/interrupts, toggles deep sleep, and falls back to full reset on timeout. Register remap backup/restore is stateful and easy to misuse if concurrent register access assumptions are violated.
