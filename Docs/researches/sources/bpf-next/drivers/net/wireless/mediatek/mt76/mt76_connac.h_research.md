# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac.h

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac.h`
- Purpose: common connac-family header defining packet types, PM/coredump/shared TXP formats, chip-detection helpers, and common helper APIs used across mt76 drivers.
- Important symbols/config: `enum rx_pkt_type`, transport header sizes (`MT_USB_TXD_SIZE`, `MT_SDIO_TAIL_SIZE`, etc.), `struct mt76_connac_pm`, `struct mt76_connac_coredump`, and the dual `mt76_connac_fw_txp`/`mt76_connac_hw_txp` layout union.
- Integration role: provides chip predicates like `is_mt7663()`, `is_mt7615()`, `is_connac_v1()`, `is_mt76_fw_txp()` that govern many runtime branches in the MT7615 files.
- PM helpers: inline `mt76_connac_pm_ref/unref/skip_fw_pmctrl`, mutex wrappers, and IRQ re-enable helper are the common synchronization surface seen throughout PCI/SDIO paths.
- Risks: shared helpers encode family-wide assumptions; for example `is_mt76_fw_txp()` chooses TXP layout, so chip ID misdetection corrupts DMA descriptors.
- Study notes: this is the family contract beneath MT7615-specific code; the PM struct and chip predicates are especially important.
