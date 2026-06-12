# Chunk Research: chunk_942bdb14664b_0002

Source: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c`  
Line range: 10251-20494

## Scope

This chunk is a middle slice of the oversized RTL8814A table source. It starts inside the already-open `rtw8814a_rf_b[]` RF radio table, completes RF path B, contains all of `rtw8814a_rf_c[]` and `rtw8814a_rf_d[]`, then enters the TX power limit data region. The chunk includes complete TX power limit arrays for the default table and types 0, 1, 2, 3, and 5, and ends inside the opening section of `rtw8814a_txpwr_lmt_type7[]`.

## APIs And Exported Tables

- `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_b, B)` at line 10548 exports the path-B RF table completed by this chunk as `rtw8814a_rf_b_tbl`.
- `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_c, C)` at line 12551 exports the full path-C RF table defined at lines 10550-12549 as `rtw8814a_rf_c_tbl`.
- `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_d, D)` at line 14583 exports the full path-D RF table defined at lines 12553-14581 as `rtw8814a_rf_d_tbl`.
- `RTW_DECL_TABLE_TXPWR_LMT(...)` exports typed power-limit tables for `rtw8814a_txpwr_lmt`, `rtw8814a_txpwr_lmt_type0`, `type1`, `type2`, `type3`, and `type5` at lines 15560, 16537, 17514, 18491, 19468, and 20445.
- `rtw8814a_txpwr_lmt_type7[]` begins at line 20447, but its declaration and `RTW_DECL_TABLE_TXPWR_LMT(rtw8814a_txpwr_lmt_type7)` are outside this chunk.

The RF macros expand through `RTW_DECL_TABLE_PHY_COND_CORE` to `const struct rtw_table` instances with `.parse = rtw_parse_tbl_phy_cond`, `.do_cfg = rtw_phy_cfg_rf`, and `.rf_path = RF_PATH_B/C/D`. The TX power limit macro creates `struct rtw_table` instances with `.parse = rtw_parse_tbl_txpwr_lmt`.

## Control Flow

RF table data is not executable code, but the `u32` streams drive `rtw_parse_tbl_phy_cond()`. Each two-word tile is interpreted either as a conditional marker or as an `{ addr, data }` RF write. Conditional markers such as `0x80000001`, `0x90000002`, `0xA0000000`, and `0xB0000000` encode `if`/`elif`/`else`/`endif` style branch control through `struct rtw_phy_cond`. When a branch matches the current hardware condition, `rtw_phy_cfg_rf()` writes `data` to RF register `addr` on the table's fixed RF path with `rtw_write_rf(..., RFREG_MASK, data)` and delays briefly.

Within this range, the RF tables repeatedly bracket register sequences by RFE/package/interface conditions. Visible programming patterns include path-local writes to RF registers `0x018`, `0x03A`-`0x03C`, `0x034`-`0x038`, `0x051`-`0x066`, `0x081`-`0x08D`, `0x0DF`, and `0x0EF`. The chunk starts in the tail of an RF-B conditional block programming register `0x036`, then continues through RF-B final calibration/control writes, RF-C setup, RF-D setup, and their table exports.

TX power limit tables are parsed by `rtw_parse_tbl_txpwr_lmt()`. For each `struct rtw_txpwr_lmt_cfg_pair`, the parser records the configured regulatory domain bit and calls `rtw_phy_set_tx_power_limit(rtwdev, regd, band, bw, rs, ch, txpwr_lmt)`. After the table is consumed, missing regulatory domains are filled from an alternative domain or world-wide defaults, and `rtw_xref_txpwr_lmt()` cross-fills related 5 GHz rate-section limits.

## State And Data Shape

The RF portion stores immutable `static const u32` arrays. The parser treats them as packed pairs, so the count and ordering of 32-bit words are part of the ABI between generated table data and `rtw_parse_tbl_phy_cond()`. The path is not embedded in each data row; it comes from the exported `rtw_table.rf_path`.

The TX power limit portion stores immutable arrays of:

```c
struct rtw_txpwr_lmt_cfg_pair {
	u8 regd;
	u8 band;
	u8 bw;
	u8 rs;
	u8 ch;
	s8 txpwr_lmt;
};
```

The complete TX power limit tables visible in this chunk each have 972 entries: default, type0, type1, type2, type3, and type5. The first 47 entries of `type7` are visible before the line-range cutoff. Values use `63` as a frequent high/sentinel-like limit in 5 GHz upper channel rows; interpretation is outside this table file and belongs to the PHY power-limit code.

The chunk mutates no runtime state directly. Runtime state is changed only when exported tables are loaded: RF registers are written by `rtw_phy_cfg_rf()`, and HAL TX power limit matrices are populated by `rtw_parse_tbl_txpwr_lmt()`.

## Dependencies

- Local includes at the file top, outside this chunk: `main.h`, `phy.h`, and `rtw8814a_table.h`.
- Table declaration and parsing types: `struct rtw_table` in `main.h`, `struct rtw_txpwr_lmt_cfg_pair` and `RTW_DECL_TABLE_*` macros in `phy.h`.
- RF execution path: `rtw_parse_tbl_phy_cond()`, `check_positive()`, `rtw_phy_cfg_rf()`, `rtw_write_rf()`, `RFREG_MASK`, and `enum rtw_rf_path`.
- TX power limit execution path: `rtw_parse_tbl_txpwr_lmt()`, `rtw_phy_set_tx_power_limit()`, `rtw_regd_has_alt()`, `rtw_cfg_txpwr_lmt_by_alt()`, and `rtw_xref_txpwr_lmt()`.
- Board/RFE selection: `rtw_chip_board_info_setup()` loads `rfe_def->txpwr_lmt_tbl`; for RTL8814A, visible `rtw8814a_rfe_defs` outside this chunk select at least `rtw8814a_txpwr_lmt_type0_tbl` for RFE 0 and `rtw8814a_txpwr_lmt_type1_tbl` for RFE 1. Other tables in this chunk may be externally declared but not selected by the visible `rtw8814a.c` RFE map.

## Risks

- The line range starts inside `rtw8814a_rf_b[]`; interpreting only this chunk without the previous lines loses the opening declaration and earlier conditional context for RF-B.
- The line range ends inside `rtw8814a_txpwr_lmt_type7[]`; the `type7` table is incomplete here and must not be treated as a valid standalone table from this chunk alone.
- RF conditional markers are encoded as ordinary-looking `u32` values. Any insertion, deletion, odd word count, or branch marker corruption can desynchronize `rtw_parse_tbl_phy_cond()` and cause writes to the wrong RF registers or wrong hardware variants.
- RF-C and RF-D are mostly parallel to RF-B but not byte-identical; for example RF-D has distinct `0x03B` values around its early gain-programming blocks. Bulk deduplication or mechanical edits across paths would risk changing path-specific calibration.
- TX power limit entries rely on compact numeric enums for regulatory domain, band, bandwidth, rate section, and channel index. The table has no named initializers, so enum drift or mistaken column order would silently misconfigure regulatory limits.
- Several exported TX power limit tables in this chunk may not be referenced by the visible RTL8814A RFE definition table. Dead-looking tables should not be removed without checking other build configurations, external declarations, or downstream references.

## Unresolved Cross-Chunk References

- `rtw8814a_rf_b[]` begins before line 10251. The complete RF-B setup, including array declaration and early register programming, is in the previous chunk.
- `rtw8814a_txpwr_lmt_type7[]` continues after line 20494 and is exported later. The rest of type7 and subsequent type8/power-tracking tables are in the next chunk.
- The file header, earlier MAC/AGC/BB/BB-PG/RF-A tables, and all `extern` declarations in `rtw8814a_table.h` are outside this chunk.
- The precise numeric meanings of `regd`, `band`, `bw`, `rs`, and `ch` depend on enums and parser logic outside this chunk, especially regulatory and PHY code.
- Runtime selection of `rtw8814a_rf_*_tbl` and the full RFE table wiring live outside this source slice in chip setup code.
