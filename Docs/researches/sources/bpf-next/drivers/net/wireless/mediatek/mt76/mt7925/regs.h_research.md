# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/regs.h

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/regs.h`
Purpose: MT7925-specific register and bitfield definitions layered on top of shared `mt792x_regs.h`.

Important symbols/configuration: MDP RX routing/filter bits, WFDMA interrupt masks, HIF remap registers (`MT_HIF_REMAP_L1/L2`), WFSYS reset register, WTBL update control, and MT7925-specific RX/TX interrupt aggregation macros.

Dependencies/integration: consumed heavily by `pci.c`, DMA code, MAC init, and WTBL operations. It extends shared register space with chip-specific MMIO layout details required for remapped access.

Risks/study notes: remap macros are central to PCI MMIO correctness; the `CONFIG_MT76_DEV` conditional on `MT_HIF_REMAP_BASE_L2` means debug/developer builds can alter address translation behavior.
