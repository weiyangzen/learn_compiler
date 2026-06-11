# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/pci_mac.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/pci_mac.c`
- Purpose: contains MMIO-specific TX preparation details, DMA reset, MCU/HIF reset signaling, and the main SER-style reset recovery workqueue.
- Important symbols: `mt7615_write_fw_txp()` fills firmware TXP metadata for MT7615 MMIO; `mt7615_tx_prepare_skb()` allocates a token, optionally updates sampled rates, emits TXWI via `mt7615_mac_write_txwi()`, and chooses FW-vs-HW TXP formatting based on chip.
- Reset flow: `mt7615_mac_reset_work()` stops mac80211 queues, marks reset states, cancels MAC/ROC work, drains queues, disables worker/NAPI, notifies firmware via `mt7615_hif_int_event_trigger()`, performs DMA/token reset if firmware reports `RESET_DONE`, then re-enables datapath, wakes queues, restores beacons, and restarts periodic MAC work.
- Dependencies: uses `../dma.h`, `mac.h`, MCU helpers/macros, PM mutex wrappers, and register definitions from `regs.h`.
- Risks: recovery correctness depends on bit-level MCU handshake (`STOP_PDMA`, `RESET_DONE`, `RECOVERY_DONE`, `NORMAL_STATE`); races with concurrent TX/NAPI/work items are the main failure surface.
- Study notes: this is the best file for understanding MT7615 error recovery semantics and how firmware participates in host reset.
