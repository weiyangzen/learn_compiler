# Chunk Research: chunk_9a3140185bd2_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`
Line range: 1-11730

## Scope

This chunk is the opening portion of the Realtek RTW8822C PHY/RF table source. It is almost entirely static configuration data, not executable algorithm code. The covered range contains:

- file headers and dependencies at lines 1-8;
- a complete empty `rtw8822c_mac[]` table and its table descriptor declaration at lines 10-13;
- a complete `rtw8822c_agc[]` AGC table and descriptor declaration at lines 15-1858;
- a complete `rtw8822c_bb[]` baseband table and descriptor declaration at lines 1860-3303;
- a complete `rtw8822c_bb_pg_type0[]` power-by-rate table and descriptor declaration at lines 3305-3354;
- the beginning of `rtw8822c_rf_a[]` at line 3356, continuing past line 11730 and therefore not complete in this chunk.

## APIs And Symbols

The chunk defines static backing arrays and uses declaration macros to publish selected arrays as `const struct rtw_table` objects:

- `rtw8822c_mac[]` is empty. `RTW_DECL_TABLE_PHY_COND(rtw8822c_mac, rtw_phy_cfg_mac)` emits `rtw8822c_mac_tbl` with `.parse = rtw_parse_tbl_phy_cond` and `.do_cfg = rtw_phy_cfg_mac`.
- `rtw8822c_agc[]` is a `u32` pair stream. `RTW_DECL_TABLE_PHY_COND(rtw8822c_agc, rtw_phy_cfg_agc)` emits `rtw8822c_agc_tbl` with the conditional PHY-table parser and AGC register write callback.
- `rtw8822c_bb[]` is a `u32` pair stream. `RTW_DECL_TABLE_PHY_COND(rtw8822c_bb, rtw_phy_cfg_bb)` emits `rtw8822c_bb_tbl` with the conditional PHY-table parser and BB register write/delay callback.
- `rtw8822c_bb_pg_type0[]` is an array of `struct rtw_phy_pg_cfg_pair`. `RTW_DECL_TABLE_BB_PG(rtw8822c_bb_pg_type0)` emits `rtw8822c_bb_pg_type0_tbl` with `.parse = rtw_parse_tbl_bb_pg`.
- `rtw8822c_rf_a[]` starts here as a static `u32` RF register table, but this chunk does not include its closing brace or `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_a, A)`. The public `rtw8822c_rf_a_tbl` descriptor is therefore a cross-chunk symbol, not fully visible here.

The declarations rely on `struct rtw_table` from `main.h` and table macros from `phy.h`. Public extern declarations for the emitted table descriptors are in `rtw8822c_table.h`.

## Control Flow

This file does not call functions directly. Runtime control flow is indirect and table-driven:

- `rtw8822c_hw_spec` in `rtw8822c.c` points `.mac_tbl`, `.agc_tbl`, `.bb_tbl`, `.rfk_init_tbl`, and `.rf_tbl[]` at table descriptors from this file.
- `rtw_phy_load_tables()` loads the chip tables through `rtw_load_table()`, which dispatches to `tbl->parse`.
- For `rtw8822c_mac_tbl`, `rtw8822c_agc_tbl`, and `rtw8822c_bb_tbl`, `rtw_parse_tbl_phy_cond()` scans the `u32` stream as address/data pairs or conditional control tiles. Matched data pairs are passed to the descriptor's `.do_cfg` callback.
- For `rtw8822c_bb_pg_type0_tbl`, `rtw_parse_tbl_bb_pg()` iterates fixed `struct rtw_phy_pg_cfg_pair` entries and stores decoded per-rate power offsets into HAL state.
- The visible RF-A entries will later be consumed through the same conditional PHY parser once the out-of-chunk `rtw8822c_rf_a_tbl` descriptor is reached. That descriptor should set `.do_cfg = rtw_phy_cfg_rf` and `.rf_path = RF_PATH_A`.

The `u32` tables contain explicit conditional markers such as `0x83000000`, `0x90000015`, `0x93000015`, `0xA0000000`, and `0xB0000000`. These are interpreted by `rtw_parse_tbl_phy_cond()` as branch and condition records, not as ordinary register addresses. Visible conditional regions select different AGC/BB/RF writes for package, cut, interface, or RFE conditions represented in `hal->phy_cond`.

## State Effects

The MAC table has no state effect because it is empty.

The AGC table primarily targets baseband/AGC register addresses around `0x1D70` and `0x1D90`, repeatedly programming long indexed sequences under several condition blocks. At runtime `rtw_phy_cfg_agc()` writes each matched pair with `rtw_write32(rtwdev, addr, data)`.

The BB table writes many baseband registers across ranges including `0x800`-`0xDF8`, `0x1800`-`0x1EF8`, `0x3A00`-`0x3AA4`, and `0x4000`-`0x41FC`. It includes repeated writes to the same register to stream indexed data, for example `0x1E84`, `0x1830`, `0x4130`, and `0x1D94`. `rtw_phy_cfg_bb()` also treats special pseudo-addresses `0xfe`, `0xfd`, `0xfc`, `0xfb`, `0xfa`, and `0xf9` as sleep/delay commands, though this chunk's prominent BB entries are normal register/data pairs.

The BB power-group table stores 47 visible per-band/per-path/per-stream power-by-rate records. Entries use full masks (`0xffffffff`) and addresses such as `0x0c20`-`0x0c4c` for RF path 0 and `0x0e20`-`0x0e4c` for RF path 1. The parser maps those addresses to OFDM/HT/VHT rate groups and writes offsets into `hal->tx_pwr_by_rate_offset_2g` or `hal->tx_pwr_by_rate_offset_5g`.

The RF-A prefix starts by setting RF registers such as `0x000`, `0x018`, `0x093`, `0x0DE`, then enters many condition blocks for RF registers including `0x08E`, `0x085`, `0x0EE`, `0x033`, `0x03E`, and `0x03F`. The chunk ends in the middle of a repeated RF indexed programming sequence at line 11730.

## Dependencies

Direct includes:

- `main.h`: provides `struct rtw_dev`, `struct rtw_table`, `rtw_load_table()`, chip metadata, and RFE structures.
- `phy.h`: provides table declaration macros, parser/callback prototypes, `struct rtw_phy_pg_cfg_pair`, RF path constants, masks, and PHY helper declarations.
- `rtw8822c.h`: chip-specific declarations used elsewhere in this source file; not materially exercised by the completed tables in this chunk.
- `rtw8822c_table.h`: extern declarations for the generated table descriptors.

Runtime dependencies outside this chunk:

- `rtw_parse_tbl_phy_cond()`, `rtw_parse_tbl_bb_pg()`, `rtw_phy_cfg_mac()`, `rtw_phy_cfg_agc()`, `rtw_phy_cfg_bb()`, and `rtw_phy_cfg_rf()` in `phy.c`;
- `rtw8822c_hw_spec` and `rtw8822c_rfe_defs` in `rtw8822c.c`;
- later portions of `rtw8822c_table.c` for the rest of `rtw8822c_rf_a[]`, all of `rtw8822c_rf_b[]`, transmit-power-limit tables, DPK tables, and MP calibration initialization.

## Risks And Edge Cases

- `rtw8822c_rf_a[]` is intentionally split by the requested range. Any report or transformation that treats line 11730 as the end of RF-A would create a malformed table and lose the eventual `rtw8822c_rf_a_tbl` descriptor.
- The `u32` conditional table format is positional. Adding or deleting one word can desynchronize address/data pairs or condition/condition2 pairs and cause broad hardware misconfiguration.
- Many repeated writes are not duplicates in the ordinary sense; they are command streams to indexed RF/BB registers. Deduplication or sorting would change hardware behavior.
- The `rtw8822c_mac_tbl` descriptor has size zero. Consumers must tolerate an empty table; the existing parser does because its loop end is equal to its start.
- The BB power-group table relies on parser knowledge of specific register addresses. Unknown addresses trigger warnings in the rate-decoding helper and may silently leave rate offsets unchanged.
- RFE selection connects this chunk to later power-limit tables: `RTW_DEF_RFE(8822c, 0, 0, 0)` and `RTW_DEF_RFE(8822c, 0, 5, 0)` reference `rtw8822c_bb_pg_type0_tbl` from this chunk but `rtw8822c_txpwr_lmt_type0_tbl` and `rtw8822c_txpwr_lmt_type5_tbl` from later chunks.

## Unresolved Cross-Chunk References

- Completion of `rtw8822c_rf_a[]` and declaration of `rtw8822c_rf_a_tbl` occur after line 11730.
- `rtw8822c_rf_b[]` and `rtw8822c_rf_b_tbl` are later in the same file and are loaded alongside RF-A through `chip->rf_tbl[]`.
- `rtw8822c_txpwr_lmt_type0_tbl` and `rtw8822c_txpwr_lmt_type5_tbl` are required by `rtw8822c_rfe_defs` but are outside this chunk.
- `rtw8822c_dpk_afe_no_dpk_tbl`, `rtw8822c_dpk_afe_is_dpk_tbl`, `rtw8822c_dpk_mac_bb_tbl`, and `rtw8822c_array_mp_cal_init_tbl` are declared later and affect RF calibration flows outside the normal AGC/BB/RF table load sequence.
