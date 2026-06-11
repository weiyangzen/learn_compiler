# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_lpphy.h

Source group: `group-002779-8d5c3384a112`
Grouped report: `Docs/researches/groups/group-002779-8d5c3384a112_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_lpphy.h`

Purpose: public interface and address-encoding macros for LP-PHY table operations and TX gain/table initialization.

Important symbols and configuration:
- `B43_LPTAB_TYPEMASK`, `B43_LPTAB_8BIT`, `B43_LPTAB_16BIT`, `B43_LPTAB_32BIT` reserve the high nibble of the logical offset to encode element width.
- `B43_LPTAB8/16/32(table, offset)` build logical table addresses as `((table) << 10) | offset | type`, so callers do not manually manage width/type bits.
- `B43_LPTAB_TXPWR_R2PLUS` and `B43_LPTAB_TXPWR_R0_1` name the TX-power lookup table bases for newer vs older PHY revisions.
- `struct lpphy_tx_gain_table_entry { u8 gm, pga, pad, dac, bb_mult; }` is the compact per-entry format consumed by the implementation’s gain-table writers.
- Exported APIs cover single/bulk table read/write, B2062/B2063 init uploads, generic TX gain writing, and revision-specific LP-PHY table initialization.

Dependencies:
- Requires `struct b43_wldev` from included driver headers at use sites.
- The bulk access comment establishes an ABI expectation: returned/stored data is in host endianness and should be treated as typed arrays, not raw byte streams.

Integration role:
- This header is the contract between LP-PHY users and the implementation in `tables_lpphy.c`.
- It centralizes the logical addressing scheme, which is important because the `.c` helpers decode width/type entirely from these macros.

Risks:
- The logical offset encoding is compact but easy to misuse if callers pass raw integers instead of `B43_LPTAB*()` macros.
- `bb_mult` is typed as `u8`; that matches visible table data, but it means the struct is a compact logical format rather than a direct representation of the wider packed hardware words.

Study notes:
- The key thing to remember is that “offset” in this API is not just an offset; it also carries the table width/type tag.
- The header comment on bulk access is important for anyone reusing the API across architectures or serialization boundaries.
