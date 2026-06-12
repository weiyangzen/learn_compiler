# Chunk Research: chunk_bce4ac80b040_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822b_table.c`
Line range: 12322-22204

## Scope

This chunk is a Realtek RTW88 RTL8822B hardware table segment. It contains data tables and table-declaration macros only; it defines no executable functions. The requested range starts in the middle of the `static const u32 rtw8822b_rf_a[]` RF path A table, finishes that table, defines the full `rtw8822b_rf_b[]` RF path B table, and defines three complete RTL8822B transmit-power-limit tables:

- `rtw8822b_txpwr_lmt_type0[]`
- `rtw8822b_txpwr_lmt_type2[]`
- `rtw8822b_txpwr_lmt_type5[]`

The chunk ends at `RTW_DECL_TABLE_TXPWR_LMT(rtw8822b_txpwr_lmt_type5);`.

## APIs Defined In This Chunk

The visible API surface is the set of `const struct rtw_table` objects emitted by declaration macros. These are exported through `rtw8822b_table.h` and consumed by RTL8822B chip/RFE setup code.

### RF Radio Tables

- `RTW_DECL_TABLE_RF_RADIO(rtw8822b_rf_a, A)` declares `rtw8822b_rf_a_tbl`, backed by the `rtw8822b_rf_a[]` data array that began before this chunk. The table uses `rtw_parse_tbl_phy_cond`, `rtw_phy_cfg_rf`, and `RF_PATH_A`.
- `static const u32 rtw8822b_rf_b[]` is fully visible in this chunk and is declared by `RTW_DECL_TABLE_RF_RADIO(rtw8822b_rf_b, B)` as `rtw8822b_rf_b_tbl`, using `rtw_parse_tbl_phy_cond`, `rtw_phy_cfg_rf`, and `RF_PATH_B`.
- Both RF tables are address/data streams encoded as pairs of 32-bit words. Ordinary entries are RF register address plus register data; entries with high condition bits such as `0x8...`, `0x9...`, `0xA...`, and `0xB...` are parsed as conditional branch/control tiles by `rtw_parse_tbl_phy_cond`.

### TX Power Limit Tables

- `rtw8822b_txpwr_lmt_type0_tbl`, `rtw8822b_txpwr_lmt_type2_tbl`, and `rtw8822b_txpwr_lmt_type5_tbl` are emitted by `RTW_DECL_TABLE_TXPWR_LMT(...)`.
- Each table contains 586 `struct rtw_txpwr_lmt_cfg_pair` records shaped as `{ regd, band, bw, rs, ch, txpwr_lmt }`.
- The `regd` values visible here are primarily `0`, `1`, and `2`, corresponding to FCC, MKK, and ETSI in `enum rtw_regulatory_domains`; worldwide (`RTW_REGD_WW`) is filled indirectly by the parser as a minimum/fallback aggregate.
- `band` uses the PHY band IDs consumed by `rtw_phy_set_tx_power_limit`: visible values are `0` for 2.4 GHz and `1` for 5 GHz.
- `bw` ranges over the three `RTW_CHANNEL_WIDTH_MAX` slots. `rs` ranges over rate sections, with this 2SS chip using CCK, OFDM, HT 1S/2S, and VHT 1S/2S sections in these tables.
- `ch` holds representative channel numbers: 2.4 GHz channels `1` through `14` and 5 GHz channel centers/groups such as `38`, `46`, `54`, `62`, `102`, `110`, `118`, `126`, `134`, `142`, `151`, `159`, plus 40/80 MHz center-channel style entries such as `42`, `58`, `106`, `122`, `138`, and `155`.

## Control Flow

There is no direct C control flow in this chunk. Runtime control is data-driven through the RTW table loader:

- RTL8822B chip setup stores `&rtw8822b_rf_a_tbl` and `&rtw8822b_rf_b_tbl` in `rtw8822b_hw_spec.rf_tbl`.
- `rtw_phy_load_tables()` iterates over available RF paths and calls `rtw_load_table()` for each path table. `rtw_load_table()` dispatches to `tbl->parse`.
- For RF tables, `rtw_parse_tbl_phy_cond()` walks the data as `union phy_table_tile` items, tracks IF/ELIF/ELSE/ENDIF-like conditional state, checks the current `hal->phy_cond`/`phy_cond2`, and calls `rtw_phy_cfg_rf()` only for matched entries.
- `rtw_phy_cfg_rf()` writes each matched RF address/data pair to `rtw_write_rf(rtwdev, tbl->rf_path, addr, RFREG_MASK, data)` and delays briefly. Special RF addresses `0xffe` and `0xfe` are delay commands rather than register writes.
- RTL8822B RFE setup selects one tx-power-limit table via `rtw8822b_rfe_defs`: RFE 2 uses type 2, RFE 3 uses type 0, and RFE 5 uses type 5.
- `rtw_chip_board_info_setup()` loads the selected `txpwr_lmt_tbl` after PHY power initialization and PHY page table loading, then calls power-by-rate and power-limit configuration.
- `rtw_parse_tbl_txpwr_lmt()` applies every visible `{ regd, band, bw, rs, ch, txpwr_lmt }` record through `rtw_phy_set_tx_power_limit()`, fills missing regulatory domains from configured alternatives or worldwide defaults, and finally cross-references 5 GHz power limits.

## State And Data Effects

The RF tables program RTL8822B RF path state:

- The tail of `rtw8822b_rf_a[]` continues conditional RF path A register programming. Visible writes include repeated programming of registers such as `0x03f`, `0x03e`, `0x033`, `0x0ef`, `0x0b0`, `0x0c4`, and `0x0cc` under multiple hardware-condition branches.
- The full `rtw8822b_rf_b[]` table mirrors the same general RF initialization role for RF path B, starting with register `0x000 = 0x00030000` and many conditional register programs for RFE/cut/interface/package combinations.
- Conditional tiles gate RF writes against the driver's detected PHY condition state. Incorrect branch matching would change which RF calibration/init values are applied for a board.
- RF writes mutate hardware through `rtw_write_rf`; the arrays themselves are immutable `static const` data.

The tx-power-limit tables populate `struct rtw_hal` power-limit arrays:

- For 2.4 GHz records, `rtw_phy_set_tx_power_limit()` writes `hal->tx_pwr_limit_2g[regd][bw][rs][ch_idx]`.
- For 5 GHz records, it writes `hal->tx_pwr_limit_5g[regd][bw][rs][ch_idx]`.
- The parser also updates `RTW_REGD_WW` slots to the minimum seen limit while applying concrete regulatory rows.
- Power limit values are signed 8-bit quarter-/index-style driver power values, not dBm strings. Visible entries include normal limits such as `18`, `20`, `22`, `24`, `26`, `28`, `30`, `32`, `36`, and sentinel-like `63` entries for some high-band 5 GHz combinations.
- Types 0, 2, and 5 share the same record shape and much of the same channel/rate coverage, but differ in specific limit values. For example, type 2 and type 5 have several higher FCC 5 GHz VHT/HT entries than type 0.

## Dependencies

- `RTW_DECL_TABLE_RF_RADIO` and `RTW_DECL_TABLE_TXPWR_LMT` are defined in `phy.h`; they build `struct rtw_table` descriptors from the local static arrays.
- `struct rtw_table` and `rtw_load_table()` are defined in `main.h`.
- RF parsing depends on `struct rtw_phy_cond`, `struct rtw_phy_cond2`, `BRANCH_IF`, `BRANCH_ELIF`, `BRANCH_ELSE`, and `BRANCH_ENDIF` encoding. Those condition bitfields are in `main.h`; the parser is in `phy.c`.
- RF writes depend on `rtw_write_rf()`, `RFREG_MASK`, and the RF path ID stored in the table descriptor.
- TX power parsing depends on `struct rtw_txpwr_lmt_cfg_pair`, `rtw_parse_tbl_txpwr_lmt()`, `rtw_phy_set_tx_power_limit()`, `rtw_regd_has_alt()`, and `rtw_xref_txpwr_lmt()`.
- Channel numbers must be accepted by `rtw_channel_to_idx()` for the selected band. Invalid combinations trigger a warning in `rtw_phy_set_tx_power_limit()` and are ignored.
- Table selection depends on RTL8822B RFE definitions in `rtw8822b.c`: `[2] = RTW_DEF_RFE(8822b, 2, 2, 0)`, `[3] = RTW_DEF_RFE(8822b, 3, 0, 0)`, and `[5] = RTW_DEF_RFE(8822b, 5, 5, 0)`.

## Risks And Invariants

- The chunk begins mid-`rtw8822b_rf_a[]`; lines 12322 onward cannot be interpreted as a standalone C object without the preceding array declaration and current conditional parser state from earlier lines.
- RF arrays must have an even count of `u32` words because `rtw_parse_tbl_phy_cond()` interprets them as address/data pairs through `tbl->size / 2`.
- Conditional marker words must remain aligned as pairs. A missing or extra literal can shift every following RF write and corrupt hardware initialization.
- RF register values are chip/board calibration data. Mechanical edits, deduplication, or formatting that changes values can break radio bring-up, path gain, calibration, coexistence behavior, or regulatory output.
- The branch encoding is endian-sensitive through `struct rtw_phy_cond` bitfields. The driver assumes table literal encoding matches the parser's condition layout.
- TX power limit records must stay inside enum bounds: `regd < RTW_REGD_MAX`, `bw < RTW_CHANNEL_WIDTH_MAX`, `rs < RTW_RATE_SECTION_NUM`, and a valid channel index for the selected band.
- Regulatory values are compliance-sensitive. Raising a limit or selecting the wrong RFE table can violate regional transmit-power requirements.
- The `63` tx-power-limit values appear to function as permissive or effectively unbounded maxima in specific rows. Callers must preserve parser clamping and worldwide-min aggregation semantics rather than treating these as ordinary low limits.
- Because only FCC/MKK/ETSI domains are explicitly present, the fallback/alternative regulatory-domain logic in `rtw_parse_tbl_txpwr_lmt()` is part of the effective behavior of these tables.
- The type0/type2/type5 tables are similar but not identical. Copying values across types without checking the board/RFE mapping would silently change behavior for a subset of hardware modules.

## Unresolved Cross-Chunk References

- The declaration and first portion of `rtw8822b_rf_a[]` are before line 12322; this chunk only observes the tail and its closing declaration macro.
- The active RF conditional context at the first visible line may have been opened before line 12322, so the first visible `0x93000004` branch marker cannot be fully explained from this chunk alone.
- Earlier tables in the same file define `rtw8822b_mac_tbl`, `rtw8822b_agc_tbl`, `rtw8822b_bb_tbl`, and the `rtw8822b_bb_pg_type*` tables loaded around these RF and power-limit tables.
- `rtw8822b_table.h` contains the external declarations consumed by `rtw8822b.c`; it is outside the requested line range.
- The RFE extraction path from efuse/board data to `rtw_get_rfe_def()` is outside this chunk, but it determines which of the three tx-power-limit tables is loaded.
- The exact hardware meaning of RF registers such as `0x03f`, `0x03e`, `0x033`, and `0x0ef` is not documented in this generated table chunk; it must be resolved from Realtek RF register documentation or adjacent driver code.
