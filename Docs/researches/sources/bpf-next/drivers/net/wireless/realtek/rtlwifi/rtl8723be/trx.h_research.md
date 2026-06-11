# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/trx.h

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/trx.h`
- Purpose: descriptor ABI header for RTL8723BE, containing bitfield accessors, descriptor sizes, early-mode helpers, RX PHY structs, and packed TX/RX descriptor layouts.
- Important symbols/config: `TX_DESC_SIZE`, `RX_DESC_SIZE`, `USB_HWDESC_HEADER_LEN`, the `set_tx_desc_*` / `get_rx_desc_*` inline helpers, `phy_status_rpt`, `rx_fwinfo_8723be`, `tx_desc_8723be`, `rx_desc_8723be`.
- Dependencies/integration: used directly by `trx.c`; accessors rely on kernel bit helpers `le32p_replace_bits` and `le32_get_bits`. The packed structs document the intended descriptor layout but the code mostly uses manual bit extraction helpers instead of field access.
- Risks/study notes: helper definitions are the true executable ABI, and they do not always visually mirror the packed bitfield structs. For example, `get_rx_desc_rxmcs()` reads bits `6:0` while the struct describes `rxmcs:6` plus a separate `rxht` bit; this deserves care when auditing rate decoding.
