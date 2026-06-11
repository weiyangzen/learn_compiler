# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/trx.h

Source group: `group-002879-983bcba12ef4`
Grouped report: `Docs/researches/groups/group-002879-983bcba12ef4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/trx.h`
Descriptor and PHY-report definition header for RTL8821AE. It provides constants (`TX_DESC_SIZE`, `RX_DESC_SIZE`, `RX_DRV_INFO_SIZE_UNIT`, `USB_HWDESC_HEADER_LEN`), a dense set of inline set/get bitfield helpers for TX/RX descriptors, the `RTL8821AE_RX_HAL_IS_CCK_RATE` macro, and packed layout structs for `phy_status_rpt`, `rx_fwinfo_8821ae`, `tx_desc_8821ae`, and `rx_desc_8821ae`. Dependencies are Linux endian/bit helpers plus rate/register constants defined in other headers. Integration role is high: this file defines the on-the-wire / on-ring ABI between driver and hardware, and `trx.c` is written almost entirely against these helpers. Risks come from tight packing assumptions: most helpers operate on 32-bit little-endian words, TX/RX buffer addresses are exposed as 32-bit setters/getters even though 64-bit fields exist in the struct, and the packed C bitfield structs should be treated as documentation rather than a portable serialization API. Study note: the inline helpers are the authoritative mapping; the C bitfield structs are useful for orientation but not obviously used for direct stores.
