# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/usb_sdio.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/usb_sdio.c`
- Purpose: hosts logic shared by MT7663 USB and SDIO for register maps, TXWI/TX status handling, dynamic rate programming, DMA scheduler init, and common registration.
- Important symbols: `mt7663_usb_sdio_reg_map[]` supplies absolute register bases for non-MMIO transports; `mt7663_usb_sdio_tx_prepare_skb()` writes a USB/SDIO TXWI in skb headroom, registers a packet ID, and pads payloads appropriately; `mt7663_usb_sdio_rate_work()` drains deferred WTBL rate updates.
- Rate/control path: `mt7663_usb_sdio_set_rates()` directly edits WTBL and LPON TSF state for sampling/probing; `mt7663_usb_sdio_tx_status_data()` polls stations on TX-status notifications.
- Initialization role: `mt7663_usb_sdio_init_hardware()` loads EEPROM and allocates the global WCID; `mt7663_usb_sdio_register_device()` sets up `rate_work`, registers mac80211, adjusts TX headroom/fragment capability for USB SG support, queues MCU init work, initializes txpower, and debugfs.
- Risks: direct WTBL writes require mutex protection and polling around `MT_WTBL_UPDATE_BUSY`; error handling in `tx_prepare_skb()` must remove `pktid` on pad failure to avoid leaking status slots.
- Study notes: this file is the shared heart of the MT7663 non-PCI datapath; read it before transport-specific USB/SDIO wrappers.
