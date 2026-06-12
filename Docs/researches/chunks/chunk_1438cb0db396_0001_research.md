# Chunk Research: chunk_1438cb0db396_0001

Source: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822b_table.c`  
Line range: 1-12321

## Scope

This chunk is the first part of the Realtek RTW8822B hardware table source. It contains static initialization data and table declarations, not hand-written runtime algorithms.

Visible contents:

- File prologue and includes for `main.h`, `phy.h`, and `rtw8822b_table.h`.
- Complete `rtw8822b_mac[]` MAC register table, exported as `rtw8822b_mac_tbl`.
- Complete `rtw8822b_agc[]` AGC table, exported as `rtw8822b_agc_tbl`.
- Complete `rtw8822b_bb[]` baseband table, exported as `rtw8822b_bb_tbl`.
- Complete BB power-by-rate tables `rtw8822b_bb_pg_type2[]`, `rtw8822b_bb_pg_type3[]`, and `rtw8822b_bb_pg_type5[]`, exported as matching `*_tbl` objects.
- Beginning of `rtw8822b_rf_a[]`, the RF path A radio table. This table continues beyond this chunk and is not declared with `RTW_DECL_TABLE_RF_RADIO` inside this line range.

## APIs And Data Surface

The chunk's public API is created by declaration macros from `phy.h`, while the raw arrays remain `static const`.

- `RTW_DECL_TABLE_PHY_COND(rtw8822b_mac, rtw_phy_cfg_mac)` defines `const struct rtw_table rtw8822b_mac_tbl` with `.parse = rtw_parse_tbl_phy_cond`, `.do_cfg = rtw_phy_cfg_mac`, `.data = rtw8822b_mac`, and `.size = ARRAY_SIZE(rtw8822b_mac)`.
- `RTW_DECL_TABLE_PHY_COND(rtw8822b_agc, rtw_phy_cfg_agc)` similarly exposes `rtw8822b_agc_tbl`, configured through `rtw_phy_cfg_agc`.
- `RTW_DECL_TABLE_PHY_COND(rtw8822b_bb, rtw_phy_cfg_bb)` exposes `rtw8822b_bb_tbl`, configured through `rtw_phy_cfg_bb`.
- `RTW_DECL_TABLE_BB_PG(...)` exposes `rtw8822b_bb_pg_type2_tbl`, `rtw8822b_bb_pg_type3_tbl`, and `rtw8822b_bb_pg_type5_tbl`, parsed by `rtw_parse_tbl_bb_pg`.
- The visible `rtw8822b_rf_a[]` data will eventually be exported by a later-line `RTW_DECL_TABLE_RF_RADIO(rtw8822b_rf_a, A)`, but that declaration is outside this chunk.

The header `rtw8822b_table.h` declares these table objects for use by chip setup code. `rtw8822b.c` wires the MAC, AGC, BB, and RF table pointers into `struct rtw_chip_info`, and RFE definitions elsewhere select the BB power-gain and TX power limit tables.

## Table Formats

`rtw8822b_mac[]`, `rtw8822b_agc[]`, `rtw8822b_bb[]`, and `rtw8822b_rf_a[]` are flat `u32` streams consumed as conditional PHY table tiles. Ordinary entries are address/data pairs. Marker-like values with high-bit patterns such as `0x8...`, `0x9...`, `0xA0000000`, `0xB0000000`, and companion `0x40000000` words are interpreted by `rtw_parse_tbl_phy_cond` as conditional control records rather than direct register writes.

The BB power-gain arrays use structured entries:

- `band`
- `rf_path`
- `tx_num`
- `addr`
- `bitmask`
- `data`

All visible BB power-gain writes use full `0xffffffff` masks and target baseband addresses in the `0xc20`-`0xc4c` and `0xe20`-`0xe4c` ranges, which correspond to the two RF paths' power-by-rate register banks.

## Control Flow

There is no direct executable control flow in this file chunk beyond macro expansion into `const struct rtw_table` objects. Runtime flow is driven by generic table loaders:

1. `rtw_phy_load_tables()` loads `chip->mac_tbl`, `chip->bb_tbl`, and `chip->agc_tbl` in that order.
2. `rtw_load_table()` calls the table's `.parse` callback.
3. For MAC, AGC, BB, and RF data, `rtw_parse_tbl_phy_cond()` walks the `u32` stream as `union phy_table_tile` records, maintains current positive/negative conditional state, and invokes `.do_cfg` only when the current condition matches the device.
4. `rtw_phy_cfg_mac()` writes MAC table entries with `rtw_write8()`.
5. `rtw_phy_cfg_agc()` writes AGC entries with `rtw_write32()`.
6. `rtw_phy_cfg_bb()` writes BB entries with `rtw_write32()` and treats special addresses `0xfe`, `0xfd`, `0xfc`, `0xfb`, `0xfa`, and `0xf9` as delay commands.
7. RF tables are loaded per RF path; for path A, later chunks finish `rtw8822b_rf_a[]` and declare it for `rtw_phy_cfg_rf()`, which uses `rtw_write_rf()` and RF-specific delay markers.
8. `rtw_parse_tbl_bb_pg()` iterates the structured BB power-gain tables and stores power-by-rate data through `rtw_phy_store_tx_power_by_rate()`.

The local ordering is meaningful. MAC table data appears first, AGC calibration tables dominate the early and middle part of the chunk, BB baseband defaults follow, BB power-gain variants follow that, and RF path A setup starts last.

## State Represented

The chunk represents immutable initialization state for RTW8822B hardware:

- MAC register defaults across low and high register offsets, including many byte-sized writes around `0x420`-`0x6de`, `0x7d4`, and `0x1448`-`0x144e`.
- AGC gain and condition-dependent calibration sequences, heavily centered on repeated writes to `0x81c`, plus path-specific AGC/control writes to baseband addresses such as `0xc50` and `0xe50`.
- BB/baseband defaults for digital PHY, CCK/OFDM/HT/VHT-related processing blocks, path A/path B register banks, tables written through indirect-looking registers such as `0x1b80`, and long repeated indexed sequences.
- Board/RFE-specific power-by-rate data for package or RFE types 2, 3, and 5. Type 2 differs from type 3/type 5 in the second half of the entries, while type 3 and type 5 are identical in this chunk.
- The initial segment of RF path A radio state, including condition-dependent values for RF register `0x001`, common RF setup registers such as `0x018`, `0x0ef`, `0x033`, `0x03e`, and `0x03f`, and many conditional branches keyed by marker records.

Because the raw values are hardware register payloads, the semantic names of individual bitfields are not available in this chunk. Meaning must be inferred from the RTW8822B register specification and from the generic parser/configuration functions.

## Dependencies

Direct source dependencies:

- `main.h` provides `struct rtw_table`, `rtw_load_table()`, chip-info table pointers, RF path enums, and common driver types.
- `phy.h` provides the table declaration macros, parser declarations, configuration callbacks, `struct rtw_phy_pg_cfg_pair`, and `struct rtw_txpwr_lmt_cfg_pair`.
- `rtw8822b_table.h` declares the external table objects produced by this source file.

Runtime dependencies:

- `phy.c` implements `rtw_parse_tbl_phy_cond()`, `rtw_parse_tbl_bb_pg()`, `rtw_phy_cfg_mac()`, `rtw_phy_cfg_agc()`, `rtw_phy_cfg_bb()`, and `rtw_phy_cfg_rf()`.
- `rtw8822b.c` binds `rtw8822b_mac_tbl`, `rtw8822b_agc_tbl`, `rtw8822b_bb_tbl`, and both RF table pointers into the RTW8822B chip descriptor.
- RFE mapping data outside this chunk must select the correct `rtw8822b_bb_pg_type*_tbl` for a board design.
- Hardware register definitions and Realtek's table generator/specification are implicit dependencies; the chunk itself has no symbolic register names or validation metadata.

## Risks

- The `u32` PHY condition streams depend on exact pair/tile alignment. Any inserted, removed, or malformed word can cause the parser to reinterpret data as branch markers or branch markers as register writes.
- `RTW_DECL_TABLE_PHY_COND_CORE` stores `.size = ARRAY_SIZE(name)`, but `rtw_parse_tbl_phy_cond()` computes the tile end as `tbl->size / 2`. Odd-sized arrays would silently drop the final word; this chunk relies on every flat table having an even number of `u32` elements.
- MAC entries are written with `rtw_write8()`, while AGC and BB entries are written with `rtw_write32()`. Moving data between tables or using an incorrect declaration macro would change access width.
- Delay sentinels are interpreted only by specific callbacks. BB delay addresses work through `rtw_phy_cfg_bb()`, while RF delay handling is separate in `rtw_phy_cfg_rf()`. A sentinel in the wrong table class could become an unintended MMIO write.
- Many conditional markers encode device, package, board, or interface variants without local names. Reviewing changes to these values is difficult and should be checked against generated sources or hardware bring-up traces.
- The BB power-gain tables use compact packed power values. A single hex digit or byte change can alter multiple rates, and the parser stores values rather than writing registers immediately.
- The chunk ends inside `rtw8822b_rf_a[]`; a standalone analysis cannot verify the RF path A array terminator, final declaration macro, or path A/path B symmetry.

## Unresolved Cross-Chunk References

- Next chunk: required to complete `rtw8822b_rf_a[]` and verify its closing brace plus `RTW_DECL_TABLE_RF_RADIO(rtw8822b_rf_a, A)`.
- Next chunk: required to compare RF path A continuation against RF path B and identify whether conditional RF sequences are mirrored, intentionally asymmetric, or board-specific.
- Later chunks: required for `rtw8822b_rf_b[]` and TX power limit tables `rtw8822b_txpwr_lmt_type0[]`, `rtw8822b_txpwr_lmt_type2[]`, and `rtw8822b_txpwr_lmt_type5[]`.
- External chip/RFE definitions: needed to determine when type 2, type 3, and type 5 BB power-gain tables are selected at runtime.
- Realtek register documentation or generated table sources: needed to map numeric register/value pairs to named hardware features and to validate condition marker encodings.
