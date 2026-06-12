# Chunk Research: chunk_8c7e3250ceb6_0004

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`
Line range: 33746-43415

## Scope

This chunk is a data-table slice from the Realtek RTW88 RTL8822C PHY/RF table source. It starts in the middle of the `static const u32 rtw8822c_rf_b[]` radio table, closes and exports that table, defines and exports all of `rtw8822c_txpwr_lmt_type0[]`, then starts `rtw8822c_txpwr_lmt_type5[]` and ends before that type5 table is complete.

The chunk contains no ordinary C functions and no explicit C loops or branches. Its behavior is driven by parser callbacks attached through `RTW_DECL_TABLE_RF_RADIO()` and `RTW_DECL_TABLE_TXPWR_LMT()`.

## APIs And Data Defined

- `rtw8822c_rf_b[]`: the chunk covers the tail of a `u32` PHY-condition/RF configuration stream that began at line 21356. In this visible tail, numeric entries alternate between condition/control words and RF register/data pairs such as register `0x033` index selects, `0x03F` data writes, `0x0EF` bank/path selectors, `0x0EE`, `0x0FE`, `0x092`, `0x08F`, `0x088`, and `0x019`. The table ends at line 39820.
- `rtw8822c_rf_b_tbl`: declared at line 39822 by `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B)`. This produces a `const struct rtw_table` with `.data = rtw8822c_rf_b`, `.size = ARRAY_SIZE(rtw8822c_rf_b)`, `.parse = rtw_parse_tbl_phy_cond`, `.do_cfg = rtw_phy_cfg_rf`, and `.rf_path = RF_PATH_B`.
- `rtw8822c_txpwr_lmt_type0[]`: a complete transmit-power-limit table at lines 39824-42165. It contains 2,341 `struct rtw_txpwr_lmt_cfg_pair` rows. Each row is `{ regd, band, bw, rs, ch, txpwr_lmt }`, matching the definition in `phy.h`.
- `rtw8822c_txpwr_lmt_type0_tbl`: declared at line 42167 by `RTW_DECL_TABLE_TXPWR_LMT(rtw8822c_txpwr_lmt_type0)`. This exports the type0 power-limit table through `rtw_parse_tbl_txpwr_lmt`.
- `rtw8822c_txpwr_lmt_type5[]`: starts at line 42169. The requested range includes its first 1,247 visible rows through line 43415, but the table continues past the chunk and closes at line 43535. The visible rows use the same `{ regd, band, bw, rs, ch, txpwr_lmt }` layout as type0.

The public declarations for the table objects are in `rtw8822c_table.h`: `rtw8822c_rf_b_tbl`, `rtw8822c_txpwr_lmt_type0_tbl`, and `rtw8822c_txpwr_lmt_type5_tbl`.

## Control Flow

For `rtw8822c_rf_b_tbl`, runtime loading goes through `rtw_load_table()`, which calls `tbl->parse`. The RF declaration macro wires this to `rtw_parse_tbl_phy_cond()`. That parser views the `u32` array as two-word tiles, interprets tiles with `pos`/`neg` condition bits as branch metadata, and calls `tbl->do_cfg` only for matched configuration tiles. For RF radio tables, `tbl->do_cfg` is `rtw_phy_cfg_rf()`, which writes the selected RF path register or applies delay pseudo-registers (`0xffe` and `0xfe`). In this table, line 39822 binds the stream specifically to RF path B.

For the transmit-power-limit tables, `RTW_DECL_TABLE_TXPWR_LMT()` wires parsing to `rtw_parse_tbl_txpwr_lmt()`. That parser iterates every `rtw_txpwr_lmt_cfg_pair`, records which regulatory domains are configured, and calls `rtw_phy_set_tx_power_limit()` with the row's regulatory domain, band, bandwidth, rate section, channel, and signed power-limit value. After the direct rows are consumed, missing regulatory domains are filled from an alternative regulatory domain or from world-wide (`RTW_REGD_WW`), then `rtw_xref_txpwr_lmt()` cross-references the resulting limit table.

Selection between type0 and type5 is outside this chunk. In `rtw8822c.c`, `rtw8822c_rfe_defs[]` maps most visible RFE options to `RTW_DEF_RFE(8822c, 0, 0, 0)` and RFE option 5 to `RTW_DEF_RFE(8822c, 0, 5, 0)`, so type0 and type5 are alternative board/RFE-specific transmit-power-limit datasets.

## State And Data Effects

- The arrays are immutable `static const` data and perform no writes by themselves.
- Loading `rtw8822c_rf_b_tbl` mutates hardware RF state for path B through `rtw_write_rf()`. The chunk's RF data includes long repeated condition-gated sequences for RF register programming, including channel/band/rate-dependent-looking groups keyed by condition words such as `0x8f000000`, `0x9f000001`, `0x91000001`, `0x92000002`, `0x93000015`, `0x94000016`, `0x95000006`, `0xA0000000`, and `0xB0000000`.
- Loading `rtw8822c_txpwr_lmt_type0_tbl` populates the driver's in-memory transmit-power-limit state for the type0 RFE configuration. Visible rows cover regulatory-domain ids including `0` through `11`, bands `0` and `1`, bandwidth ids including `0`, `1`, and `2`, rate-section ids through at least `5`, and many 2.4 GHz and 5 GHz channel numbers.
- Loading `rtw8822c_txpwr_lmt_type5_tbl` has the same state effect for the type5 RFE configuration, but this chunk only contains the beginning and middle of that table. Later rows outside the chunk are needed for the final dataset and exported table object.
- In power-limit rows, `txpwr_lmt` is an `s8`. Values such as `127` are data values accepted by the parser and likely act as a sentinel or maximum/no-limit marker in downstream power-limit logic; they are not comments or missing data.

## Dependencies

- `RTW_DECL_TABLE_RF_RADIO()` and `RTW_DECL_TABLE_TXPWR_LMT()` are defined in `phy.h`. They build `struct rtw_table` wrappers used by `rtw_load_table()`.
- `struct rtw_table` is defined in `main.h` and carries the table data pointer, element count, parser callback, optional config callback, and RF path.
- RF table parsing depends on `rtw_parse_tbl_phy_cond()`, `struct rtw_phy_cond`, `struct rtw_phy_cond2`, and the `union phy_table_tile` interpretation in `phy.c`. The parser assumes the `u32` stream is made of two-word tiles and condition/config encodings fit the bitfields.
- RF register writes depend on `rtw_phy_cfg_rf()`, `rtw_write_rf()`, and `RFREG_MASK`. Delay pseudo-registers are recognized by the RF config callback rather than by this table.
- Power-limit parsing depends on `struct rtw_txpwr_lmt_cfg_pair`, `rtw_parse_tbl_txpwr_lmt()`, `rtw_phy_set_tx_power_limit()`, regulatory-domain helpers such as `rtw_regd_has_alt()`, and `rtw_xref_txpwr_lmt()`.
- Chip integration depends on `rtw8822c.c`: `.rf_tbl = { &rtw8822c_rf_b_tbl, &rtw8822c_rf_a_tbl }` attaches the RF tables to the chip info, while `rtw8822c_rfe_defs[]` attaches `rtw8822c_txpwr_lmt_type0_tbl` or `rtw8822c_txpwr_lmt_type5_tbl` according to efuse RFE option.

## Risks And Invariants

- The chunk starts mid-array. The opening declaration, early RF-B register writes, and earlier condition context are outside the requested lines; any syntax or table-size analysis must include lines before 33746.
- The RF stream is position-sensitive. Reordering or deleting repeated-looking register/data pairs can change conditional branch pairing, RF bank selection, or path-B programming order.
- `rtw_parse_tbl_phy_cond()` computes the number of two-word tiles from `tbl->size / 2`; the RF `u32` array must remain an even-length sequence. A single added or removed `u32` corrupts every following tile interpretation.
- Condition words are encoded as data. Values that look like plain constants, including `0xA0000000` and `0xB0000000`, are part of parser control flow and should not be normalized without understanding `struct rtw_phy_cond` bitfields.
- RF pseudo-register delay entries (`0x0FE`, and any `0xffe`/`0xfe` encoded after tile interpretation) affect timing during hardware setup. Removing duplicated-looking delay entries can create hardware bring-up races.
- Transmit-power-limit rows are exhaustive calibration/regulatory data. The row order is not semantically important to C syntax, but parser side effects and fallback coverage depend on preserving all rows for each regulatory domain/band/bandwidth/rate/channel combination.
- Type0 and type5 tables are not interchangeable. Type5 visibly omits several type0 regulatory-domain ids in early groups and uses different limits for many otherwise similar tuples.
- `127` and low values such as `4`, `8`, `28`, or `30` are valid signed byte table values. Treating them as malformed extremes would produce wrong regulatory behavior.
- The requested range ends before `rtw8822c_txpwr_lmt_type5[]` closes. Editing only this chunk's visible type5 prefix can leave inconsistencies with the tail rows and the declaration at line 43537.

## Unresolved Cross-Chunk References

- The start of `rtw8822c_rf_b[]` at line 21356 and lines 21356-33745 are outside this chunk. They are required to understand the full RF-B programming sequence and any active condition nesting at the chunk boundary.
- `rtw8822c_rf_a[]` and its declaration are outside this chunk. Chip info loads `rf_tbl` as `{ B, A }`, so path ordering and symmetry require cross-checking the RF-A table.
- The tail of `rtw8822c_txpwr_lmt_type5[]` at lines 43416-43535 and the export at line 43537 are outside the requested range. The full type5 table cannot be validated from this chunk alone.
- The next table, `rtw8822c_dpk_afe_no_dpk[]`, begins at line 43539 and is outside this chunk.
- The meanings of numeric regulatory domain ids, band ids, bandwidth ids, and rate-section ids are defined elsewhere in the RTW88 stack and mac80211/regulatory code, not in this source range.
- Hardware-specific meanings for RF registers `0x033`, `0x03F`, `0x0EF`, `0x092`, and related values are not decoded in this table file; they require RTL8822C RF register documentation or driver helper context outside the chunk.
