# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/trx.h

Source group: `group-002864-a5fd2c254301`
Grouped report: `Docs/researches/groups/group-002864-a5fd2c254301_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/trx.h`
- Purpose: formal descriptor ABI definition for RTL8188EE TX/RX rings, plus packed PHY-status structs and inline bitfield accessors.
- Important symbols: sizes (`TX_DESC_SIZE`, `RX_DESC_SIZE`), setter/getter helpers for descriptor words, `struct tx_desc_88e`, `struct rx_desc_88e`, `struct rx_fwinfo_88e`, `struct phy_status_rpt`, and `RTL8188_RX_HAL_IS_CCK_RATE`.
- Dependencies/integration: used directly by `trx.c` and any ring-management code; relies on kernel helpers like `le32p_replace_bits`, `le32_get_bits`, `GENMASK`, `BIT`.
- Risks/study notes: this file is the binary contract with hardware. Bitfield ordering in packed structs is endian-sensitive and the code already special-cases one bitfield block. The “USB” naming in `USB_HWDESC_HEADER_LEN` is misleading in a PCI driver but functionally used as a generic descriptor header size.
