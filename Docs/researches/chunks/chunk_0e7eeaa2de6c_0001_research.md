# Chunk Research: chunk_0e7eeaa2de6c_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c`
Line range: 1-10250

## Scope

This chunk is the opening slice of the Realtek rtw88 RTL8814A hardware table source. It starts with the dual GPL/BSD SPDX header, includes `main.h`, `phy.h`, and `rtw8814a_table.h`, and then defines generated-style immutable PHY/MAC/RF programming data.

The visible range contains complete definitions and `struct rtw_table` declarations for:

- `rtw8814a_mac_tbl`, backed by `static const u32 rtw8814a_mac[]`.
- `rtw8814a_agc_tbl`, backed by `static const u32 rtw8814a_agc[]`.
- `rtw8814a_bb_tbl`, backed by `static const u32 rtw8814a_bb[]`.
- BB power-by-rate tables `rtw8814a_bb_pg_tbl`, `rtw8814a_bb_pg_type0_tbl`, `rtw8814a_bb_pg_type2_tbl`, `rtw8814a_bb_pg_type3_tbl`, `rtw8814a_bb_pg_type4_tbl`, `rtw8814a_bb_pg_type5_tbl`, `rtw8814a_bb_pg_type7_tbl`, and `rtw8814a_bb_pg_type8_tbl`.
- `rtw8814a_rf_a_tbl`, backed by the complete RF path A table.

The chunk also begins `static const u32 rtw8814a_rf_b[]` at line 8591, but the requested range ends at line 10250 in the middle of that initializer. The closing initializer and `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_b, B)` are outside this chunk.

## APIs And Exported Surface

The exported surface is made from macro-expanded `const struct rtw_table` objects. The backing arrays are `static const` and file-local; consumers use only the exported table symbols declared in `rtw8814a_table.h`.

The `RTW_DECL_TABLE_PHY_COND(name, cfg)` declarations wrap raw `u32` register streams in `struct rtw_table` objects with:

- `.data = name`
- `.size = ARRAY_SIZE(name)`
- `.parse = rtw_parse_tbl_phy_cond`
- `.do_cfg = rtw_phy_cfg_mac`, `rtw_phy_cfg_agc`, or `rtw_phy_cfg_bb`
- `.rf_path = 0` for non-RF tables

The `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_a, A)` declaration uses the same conditional parser but sets `.do_cfg = rtw_phy_cfg_rf` and `.rf_path = RF_PATH_A`.

The `RTW_DECL_TABLE_BB_PG(name)` declarations wrap arrays of `struct rtw_phy_pg_cfg_pair`, parsed by `rtw_parse_tbl_bb_pg`. Each entry has `{ band, rf_path, tx_num, addr, bitmask, data }` and feeds power-by-rate storage rather than writing registers directly.

The main RTL8814A chip descriptor in `rtw8814a.c` references the tables from this chunk through `.mac_tbl`, `.agc_tbl`, `.bb_tbl`, `.rf_tbl[0]`, and selected RFE definitions. RFE option 0 uses `rtw8814a_bb_pg_type0_tbl`; RFE option 1 uses the default `rtw8814a_bb_pg_tbl`. Other BB PG type tables are exported in this file/header but are not visibly selected by the two `rtw8814a_rfe_defs[]` entries inspected in `rtw8814a.c`.

## Control Flow

There are no functions or branches written as C control flow in this chunk. Runtime behavior is data-driven:

1. `rtw8814a_mac_init()` calls `rtw_load_table(rtwdev, rtwdev->chip->mac_tbl)`, which dispatches to `rtw_parse_tbl_phy_cond()` and then `rtw_phy_cfg_mac()` for matched entries. MAC entries are written as 8-bit writes.
2. `rtw8814a_phy_set_param()` powers on the BB/RF domains, then loads `bb_tbl` and `agc_tbl`. BB entries use 32-bit writes plus delay pseudo-address handling; AGC entries use 32-bit writes.
3. The same PHY setup path loads RF tables for each enabled RF path. The complete RF path A data in this chunk is parsed with `RF_PATH_A`; the RF path B table begins here but is not complete until the next chunk.
4. BB power-by-rate tables are loaded through RFE-specific paths, parsed by `rtw_parse_tbl_bb_pg()`, and stored into HAL TX power-by-rate state via `rtw_phy_store_tx_power_by_rate()`.

The raw `u32` streams contain Realtek conditional-table opcodes mixed with register/value pairs. Values such as `0x800000..`, `0x900000..`, `0xA0000000`, and `0xB0000000` are interpreted by `rtw_parse_tbl_phy_cond()` as IF/ELIF/ELSE/ENDIF-style condition tiles. Ordinary address/data pairs are applied only when the current condition block matches the device's PHY condition state.

## State And Data Model

This chunk does not allocate mutable state. It defines read-only initialization/calibration data that mutates device state only when loaded by the driver.

The MAC table at lines 9-155 programs byte-addressed MAC registers, including queue/EDCA-like register regions, interrupt/mask-looking blocks, and path-related MAC addresses. It is compact and complete in this chunk.

The AGC table at lines 157-3248 is a large conditional gain table. It repeatedly writes register `0x81c` with packed gain/index values and later writes path-specific baseband addresses such as `0xc50`, `0xe50`, `0x1850`, and `0x1a50`. Its values are selected by condition opcodes before being passed to `rtw_phy_cfg_agc()`.

The BB table at lines 3250-5442 programs baseband registers from the `0x800` range and path-specific ranges around `0xcxx`, `0exx`, `0x18xx`, and `0x1axx`. It includes delay pseudo-address support through the shared BB config callback if the table contains addresses such as `0xfe`, `0xfd`, `0xfc`, `0xfb`, `0xfa`, or `0xf9`.

The BB PG tables at lines 5444-6538 encode per-band, per-RF-path, per-TX-count power-by-rate offsets. The address pattern maps RF paths A-D to baseband register windows including `0x0c20`/`0x0e20`/`0x1820`/`0x1a20` and related offsets. Variants type0/type2/type3/type4/type5/type7/type8 mostly preserve the same shape while changing packed offset data.

The RF path A table at lines 6540-8589 is complete and exported as `rtw8814a_rf_a_tbl`. It configures RF registers such as `0x018`, `0x040`, `0x058`, `0x07f`, `0x0b0`-family entries, `0x034`-`0x036` sequences, and delay pseudo-address `0xffe`. The RF callback writes these through `rtw_write_rf()` using `RFREG_MASK` and inserts small delays.

The RF path B table begins at line 8591 and is structurally similar to RF path A, but this chunk ends while still listing repeated writes to RF register `0x036`. It is not a valid standalone C initializer within this chunk boundary.

## Dependencies

- `main.h` provides `struct rtw_table`, `rtw_load_table()`, RF path enums, `RFREG_MASK`, and broad driver types used by the parser/callback signatures.
- `phy.h` provides `struct rtw_phy_pg_cfg_pair`, the table declaration macros, parser prototypes, and config callback prototypes.
- `rtw8814a_table.h` declares the exported table symbols created by this source file.
- `phy.c` implements `rtw_parse_tbl_phy_cond()`, `rtw_parse_tbl_bb_pg()`, `rtw_phy_cfg_mac()`, `rtw_phy_cfg_agc()`, `rtw_phy_cfg_bb()`, and `rtw_phy_cfg_rf()`.
- `rtw8814a.c` wires the exported table objects into `rtw8814a_hw_spec`, loads MAC/BB/AGC/RF tables during init, and chooses RFE-specific BB PG tables.

## Risks And Review Notes

- This is hardware programming data; manual numeric edits are high risk. A single wrong address, mask-like literal, condition opcode, or RF path value can alter MAC/BB/RF initialization without producing a compiler warning.
- The conditional parser assumes the `u32` PHY/RF arrays are a sequence of two-word tiles. Odd element counts, dropped condition terminators, or misaligned insertions would corrupt all following parse interpretation.
- MAC tables use `rtw_write8()`, while AGC/BB use `rtw_write32()` and RF uses `rtw_write_rf()`. Moving an entry between table classes or using the wrong declaration macro would change access width and bus target.
- Delay sentinels are table-type-specific: BB handles `0xfe`/`0xfd`/`0xfc`/`0xfb`/`0xfa`/`0xf9`, while RF handles `0xffe` and `0xfe`. Treating these as normal register addresses would produce incorrect hardware access.
- BB PG entries are not immediate register writes; they populate TX power-by-rate state. Confusing them with BB register configuration would miss their dependency on band, RF path, TX stream count, and bitmask fields.
- The requested chunk ends mid-`rtw8814a_rf_b[]`. Any per-file merge must join this chunk with the next one before drawing conclusions about RF path B completeness or table declaration consistency.

## Unresolved Cross-Chunk References

- The remainder of `rtw8814a_rf_b[]`, its closing brace, and `RTW_DECL_TABLE_RF_RADIO(rtw8814a_rf_b, B)` are after line 10250.
- RF path C and D tables, TX power limit tables, power tracking tables, and power sequence arrays are later in the same source file and are outside this chunk.
- `rtw8814a_table.h` declares many symbols that are not defined in this chunk, including `rtw8814a_rf_c_tbl`, `rtw8814a_rf_d_tbl`, TX power limit tables, power tracking tables, and card enable/disable flows.
- The exact semantic meaning of most numeric register values depends on RTL8814A hardware documentation and the Realtek table generator, neither of which is visible in this source chunk.
