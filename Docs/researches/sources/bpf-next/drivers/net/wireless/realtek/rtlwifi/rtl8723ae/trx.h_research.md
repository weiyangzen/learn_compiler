# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/trx.h

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/trx.h`
- Purpose: descriptor/firmware-info ABI header for RTL8723E TX/RX rings. It defines descriptor sizes, bitfield accessors, packed hardware layouts, and the public TRX entry points used by a driver implementation.
- Important symbols: `TX_DESC_SIZE`, `RX_DESC_SIZE`, `TX_DESC_NEXT_DESC_OFFSET`; many `set_tx_desc_*` / `get_rx_desc_*` helpers built on `le32p_replace_bits()` and `le32_get_bits()`; packed structs `rx_fwinfo_8723e`, `tx_desc_8723e`, `rx_desc_8723e`.
- Dependencies: Linux endian/bit helpers (`__le32`, `cpu_to_le32`, `GENMASK`, `BIT`), mac80211 types in function prototypes (`ieee80211_hw`, `ieee80211_hdr`, `ieee80211_tx_info`, `ieee80211_rx_status`, `ieee80211_sta`, `sk_buff`), and rtlwifi-private types (`rtl_tcb_desc`, `rtl_stats`).
- Integration role: this is the contract between software descriptor filling/parsing code and device DMA/firmware. `clear_pci_tx_desc_content()` intentionally preserves the next-descriptor pointer area when the caller passes a full descriptor size.
- Risks: packed C bitfield structs are hardware-documentation aids, but the real stable ABI is the explicit accessor helpers; relying on bitfield layout directly would be brittle. Descriptor address setters use `u32`, so this view is strictly 32-bit DMA-address centric in the visible code.
