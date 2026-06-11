# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_usb_core.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_usb_core.c`
Purpose: shared USB data-path and beacon scheduling support. Important symbols: `mt76x02u_tx_complete_skb`, `mt76x02u_mac_start`, `mt76x02u_skb_dma_info`, `mt76x02u_tx_prepare_skb`, pre-TBTT timer/work logic, `mt76x02u_init_beacon_config`, `mt76x02u_exit_beacon_config`. Dependencies/integration: wraps TXWI with USB DMA headers, uses hrtimer/workqueue instead of MMIO interrupts for beacon updates, and shares beacon builders from `mt76x02_beacon.c`. Risks/study notes: USB beacon SRAM is capped at 8 KiB and only 5 slots, timer rearming derives from TBTT/TSF reads, and TX completion must strip both DMA and TXWI headers before returning skb to mac80211.
