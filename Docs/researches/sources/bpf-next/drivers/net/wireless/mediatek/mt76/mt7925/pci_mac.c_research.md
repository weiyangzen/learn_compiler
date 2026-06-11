# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/pci_mac.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7925/pci_mac.c`
Purpose: PCIe-specific TX preparation, token cleanup, and full MAC reset/recovery flow.

Important symbols/configuration: `mt7925e_tx_prepare_skb()` allocates a token, optionally requests TX status every `HZ/4` per station, writes TXWI via `mt7925_mac_write_txwi()`, and fills `mt76_connac_hw_txp`. `mt7925_tx_token_put()` drains the token IDR. `mt7925e_mac_reset()` tears down NAPI/worker state, resets WPDMA, re-enables transport, reloads firmware/EEPROM/MAC, then restarts PHY.

Dependencies/integration: called from PCI driver ops and reset paths; depends on shared token accounting, PM control, firmware loader, EEPROM setup, and MAC init routines.

Risks/study notes: reset path assumes ordering across IRQ disable, NAPI disable, token destruction, DMA reset, firmware reload, and worker re-enable. Token leaks or mismatched TXWI cache ownership would surface here.
