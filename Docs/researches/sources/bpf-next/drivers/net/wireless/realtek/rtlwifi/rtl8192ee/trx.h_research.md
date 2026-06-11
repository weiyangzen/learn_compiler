# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/trx.h

Source group: `group-002871-330fefea2817`
Grouped report: `Docs/researches/groups/group-002871-330fefea2817_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/trx.h`
- Purpose: descriptor layout contract for RTL8192EE TX/RX and helper accessors for manipulating little-endian descriptor words.
- Important symbols/configuration: size constants (`TX_DESC_SIZE`, `RX_DESC_SIZE`, `MAX_RECEIVE_BUFFER_SIZE`), many `set_*`/`get_*` helpers, packed structs `phy_status_rpt`, `rx_fwinfo`, `tx_desc`, `rx_desc`, and `RTL92EE_RX_HAL_IS_CCK_RATE`.
- Dependencies: generic bit helpers like `le32p_replace_bits`, `le32_get_bits`, `GENMASK`, `BIT`; consumed heavily by `trx.c` and ring-management code.
- Integration role: low-level hardware ABI for both host descriptors and PHY report interpretation.
- Risks: the file hardcodes `IS_LITTLE_ENDIAN 1`, so the packed bitfield structs are only meaningful under that assumption; comments and offsets are partly inconsistent with actual writes (for example “Dword 11” comments vs pointer arithmetic), so the inline helpers are the real source of truth.
- Study notes: use the accessor helpers, not the packed C bitfield structs, when tracing actual descriptor programming; the bitfield structs are documentation-like and compiler-layout-sensitive.
