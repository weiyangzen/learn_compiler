## `sources/bpf-next/drivers/net/wireless/broadcom/b43/tables_lpphy.c`

Purpose: LP-PHY bring-up data and table programming for Broadcom `b43`, covering radio init for B2062/B2063 frontends, generic LP-PHY table I/O helpers, base table initialization for PHY rev 0/1 vs rev 2+, and TX gain table selection/programming.

Important symbols and configuration:
- `struct b206x_init_tab_entry { offset, value_a, value_g, flags }` with `B206X_FLAG_A` / `B206X_FLAG_G` drives band-specific radio register uploads.
- `b2062_init_tab[]` and `b2063_init_tab[]` are sparse register programs: only non-default entries are emitted; many defaults remain commented out for documentation/provenance.
- `b2062_upload_init_table()` / `b2063_upload_init_table()` choose `value_g` for `NL80211_BAND_2GHZ`, otherwise `value_a`, and write through `b43_radio_write()`.
- `b43_lptab_read/write` and bulk variants implement typed LP-PHY table access by decoding `B43_LPTAB_*` tags from the high bits of the logical offset and programming `B43_LPPHY_TABLE_ADDR`, `...TABLEDATALO`, `...TABLEDATAHI`.
- Large static tables are grouped by function: noise scaling, CRS gain, filter/PS control, PLL fractions, IQ/LO calibration, OFDM/CCK gains, PAPD epsilon/multiplier tables, gain index/value tables, switch/HF tables, and TX power control.
- `lpphy_rev0_1_table_init()` and `lpphy_rev2plus_table_init()` load different table sets depending on `dev->phy.rev`; rev 2+ also clears 704 entries in table 7 first.
- `struct lpphy_tx_gain_table_entry` values are packed differently for rev `<2` vs `>=2` by `lpphy_rev0_1_write_gain_table()` and `lpphy_rev2plus_write_gain_table()`, reflecting different firmware/hardware table layouts.
- `lpphy_init_tx_gain_table()` selects one of many 128-entry TX gain tables based on PHY revision, current band, and SPROM board flags `B43_BFH_NOPA` / `B43_BFL_HGPA`.

Dependencies:
- Driver core/hardware access: `b43_radio_write`, `b43_phy_read`, `b43_phy_write`, `b43_current_band`, `B43_WARN_ON`.
- Device metadata: `struct b43_wldev`, `dev->phy.rev`, `dev->dev->chip_id`, `dev->dev->chip_rev`, `dev->dev->bus_sprom`.
- Register/table constants from `b43.h`, `phy_common.h`, `phy_lp.h`, and the companion header.

Integration role:
- This file is effectively the LP-PHY hardware data plane for initialization. Higher-level PHY setup code can call a small set of entry points and get the correct per-revision/per-band register and lookup-table population without embedding raw constants elsewhere.
- It also abstracts the table addressing ABI: callers use logical `B43_LPTAB*()` offsets instead of directly manipulating table address/data registers.

Risks:
- The logic is table-driven and dominated by magic constants; correctness depends on exact values and indices, so accidental edits are high-risk and hard to review semantically.
- `b43_lptab_read_bulk()` / `b43_lptab_write_bulk()` cast `u8 *` buffers to `u16 *`/`u32 *`; this assumes acceptable alignment and relies on host-endian interpretation, which the header explicitly documents.
- Band selection is binary: `2GHz` uses G values, everything else uses A values. Any unexpected band enum/state falls into the A-path.
- `lpphy_write_gain_table_bulk()` iterates `for (i = offset; i < count; i++)` and indexes `table[i]`; it behaves correctly for the current call pattern (`offset = 0`) but is not a generic “write `count` entries from table start” helper.
- Rev 2+ gain packing changes a high control byte based on revision and band (`0x10/0x70` vs `0x14/0x7F`); wrong branch conditions would silently misprogram TX power behavior.

Study notes:
- Read this as four layers: radio-init tables, typed LP-PHY table I/O, revision-specific base-table loads, and revision/band/board-specific TX gain programming.
- The commented-out register rows are useful: they show the full vendor register map context even though only non-default writes are active.
- The split between rev `0/1` and `2+` is structural, not cosmetic: table numbers, packing formats, and gain tables differ materially.
- For reverse engineering, `lpphy_init_tx_gain_table()` and the two `*_table_init()` functions are the main dispatch points; the massive static arrays are data sources behind them.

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
