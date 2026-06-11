# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/pci_mac.c

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7921/pci_mac.c`
- Purpose: PCIe-specific TXWI preparation and full MAC reset recovery path.
- Important symbols: `mt7921e_tx_prepare_skb()` allocates DMA tokens and writes TX descriptors/txp; `mt7921e_mac_reset()` performs queue/IRQ/NAPI reset, firmware reload, EEPROM reload, MAC init, and PHY restart.
- Dependencies: connac2 TX descriptor helpers, token APIs, PCI DMA queues, and common start/firmware functions.
- Integration role: transport-specific counterpart to common datapath/reset code, used by `pci.c` driver ops and recovery paths.
- Risks: reset path is complex and partially reorders worker/NAPI enablement around firmware reload; TX preparation nulls `tx_info->skb` after descriptor ownership transfer, so cleanup relies on downstream completion.
- Study notes: compare this reset path with generic `mac_reset_work` to see which steps belong to bus recovery versus core reinitialization.
