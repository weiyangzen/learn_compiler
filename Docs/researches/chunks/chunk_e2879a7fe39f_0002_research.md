# Chunk Research: chunk_e2879a7fe39f_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`
Line range: 11731-21779

## Scope And Position

This chunk is a partial view of the oversized Realtek RTL8822C PHY/RF table source. It starts in the middle of `static const u32 rtw8822c_rf_a[]`, covers the end of that array at line 21352, the export-style table declaration `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_a, A)` at line 21354, and the first 424 lines of `static const u32 rtw8822c_rf_b[]` beginning at line 21356.

The chunk contains no executable C functions of its own. Its behavior is data-driven: the arrays are consumed through `struct rtw_table` descriptors produced by the `RTW_DECL_TABLE_RF_RADIO` macro, then interpreted by the common rtw88 PHY conditional table parser and RF register writer.

## APIs And Exported Objects

- `rtw8822c_rf_a[]` is a file-local `u32` table defined before this chunk and terminated in this chunk at line 21352.
- `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_a, A)` creates the externally visible `const struct rtw_table rtw8822c_rf_a_tbl`. Per `phy.h`, this descriptor points at `rtw8822c_rf_a`, stores `ARRAY_SIZE(rtw8822c_rf_a)`, uses `rtw_parse_tbl_phy_cond` as `.parse`, uses `rtw_phy_cfg_rf` as `.do_cfg`, and sets `.rf_path = RF_PATH_A`.
- `rtw8822c_rf_b[]` is introduced in this chunk. The matching `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B)` occurs after this chunk, so this range only sees the start of the data array, not its descriptor.
- `rtw8822c_table.h` declares both `rtw8822c_rf_a_tbl` and `rtw8822c_rf_b_tbl` for use by the chip driver.
- `rtw8822c.c` wires these descriptors into chip info as `.rf_tbl = {&rtw8822c_rf_b_tbl, &rtw8822c_rf_a_tbl}`. `rtw_phy_load_tables()` later iterates `chip->rf_tbl[rf_path]` for `rf_path < hal.rf_path_num` and calls `rtw_load_table()` on each descriptor.

## Table Encoding Visible In This Chunk

Normal table entries are register/value pairs:

- Examples: `0x033, value`, `0x03E, value`, `0x03F, value`, `0x0EF, value`, `0x0EE, value`, `0x08E, value`.
- For RF tables, `rtw_phy_cfg_rf()` sends these to `rtw_write_rf(rtwdev, tbl->rf_path, addr, RFREG_MASK, data)` and then delays with `udelay(1)`.
- Special delay pseudo-addresses are visible in the tail of `rtw8822c_rf_a`: `0x0FE` maps to `usleep_range(100, 110)` and `0xFFE` maps to `msleep(50)` in `rtw_phy_cfg_rf()`.

Conditional markers are embedded in the same `u32` stream and are interpreted by `rtw_parse_tbl_phy_cond()`:

- `0x8f000000` is an `if`-style positive condition marker with wildcard-like condition fields.
- `0x9f000001`, `0x91000001`, `0x92000002`, and similar `0x9...` values are `elif`-style positive condition markers for cut/package/interface/RFE combinations.
- `0xA0000000` is an `else` marker.
- `0xB0000000` is an `endif` marker.
- The following words such as `0x00000000, 0x40000000, 0x00000000` are part of the condition tile layout, not ordinary RF writes.

Within this chunk, the RF A tail includes 57-58 occurrences of each common branch condition marker family, while the RF B prefix includes three full branch sets plus the beginning of a fourth. This density makes the chunk mostly a hardware profile matrix rather than straight-line initialization.

## Control Flow

The runtime control flow is external to this source range:

1. RTL8822C initialization calls `rtw_phy_load_tables()`.
2. The loader applies MAC, BB, AGC, optional BTG AGC, RFK, then each RF path table from `chip->rf_tbl`.
3. For this chip, RF path index 0 points at `rtw8822c_rf_b_tbl` and path index 1 points at `rtw8822c_rf_a_tbl`.
4. `rtw_load_table()` calls the descriptor parser.
5. `rtw_parse_tbl_phy_cond()` walks the table as condition/config tiles. It updates `is_matched` and `is_skipped` on positive/negative condition markers, and only invokes `tbl->do_cfg()` for normal entries inside the active branch.
6. `rtw_phy_cfg_rf()` performs the actual RF write or delay for each selected pair.

Inside this chunk, the visible control structure is:

- Lines 11731-13103 continue a conditional RF A block that began before this range. It completes a branch for `0x95000001` through `0x95000016`, then closes with `0xA0000000`/`0xB0000000`.
- Lines 13108-21255 contain many repeated RF A branch groups. Each group enumerates the same condition set: `0x8f000000`, `0x9f000001`, `0x91...`, `0x92...`, `0x93...`, `0x94...`, `0x95...`, then `0xA0000000` and `0xB0000000`.
- Lines 21326-21351 finish RF A with unconditional final writes and repeated `0x0EF` bank/mode selection around `0x033`, `0x03E`, and `0x03F`.
- Lines 21356-21425 start RF B with unconditional base writes, then a conditional branch group selecting `0x03F` values for different conditions.
- Lines 21426-21489 continue RF B with a branch group selecting `0x08E` values. The `0x91000001`/`0x91000002` cases use `0x000B9140`; most other visible conditions use `0x000A5540`.
- Lines 21490-21773 set additional RF B values and then run a conditional sequence that writes `0x0EE`, index register `0x033`, and data register `0x03F`. Most enumerated `0x91...` through `0x95...` conditions write `0x2A`, while wildcard/else cases write `0x3F`.
- Lines 21774-21779 begin another RF B conditional branch under `0x8f000000` and `0x0EF, 0x00010000`, but the body continues past this chunk.

## State And Data Effects

The chunk does not mutate C variables at compile time; all state effects occur when the table is parsed:

- RF register bank/page selector state is changed repeatedly through `0x0EF` and `0x0EE`.
- Index/data style RF programming uses `0x033` as an index selector followed by `0x03E` and/or `0x03F` payload writes. Many sequences set ranges of indexed RF subregisters, for example `0x033` values from `0x00` through `0x2f` in repeated groups.
- The RF A tail programs large matrices of values such as `0x00001C86`, `0x00001C02`, `0x00000F02`, `0x00000F00`, `0x00000086`, `0x00000002`, and multiple packed values ending in `...A4`, `...FF`, or calibration-like packed bitfields.
- The RF B prefix initializes path B with base RF registers `0x000`, `0x018`, `0x093`, bank register `0x0EF`, indexed register `0x033`, condition-selected data register `0x03F`, RF register `0x08E`, and front-end related register `0x085`.
- Parser-local state (`is_matched`, `is_skipped`, `pos_cond`, `pos_cond2`) determines which entries are applied for the current device condition stored in `hal->phy_cond` and `hal->phy_cond2`.

## Dependencies

- `rtw_phy_setup_phy_cond()` must have initialized `hal->phy_cond` from hardware facts: cut version, package, platform, HCI interface, and efuse RFE option. For non-8812A/8821A chips such as 8822C, `check_positive()` requires exact `cond.rfe == drv_cond.rfe` when the condition carries an RFE value.
- `rtw_parse_tbl_phy_cond()` depends on `union phy_table_tile` matching `struct phy_cfg_pair`; it treats the `u32` array as paired words and condition bitfields.
- `RTW_DECL_TABLE_RF_RADIO` depends on `ARRAY_SIZE(name)` being even enough for parser pairing. A missing or extra `u32` would desynchronize all subsequent entries.
- `rtw_phy_cfg_rf()` depends on a valid `tbl->rf_path`, `RFREG_MASK`, and `rtw_write_rf()`. The RF A descriptor sets path A; RF B's descriptor is expected after this chunk to set path B.
- The chip's `rf_path_num` controls whether both tables are loaded. The chunk assumes the surrounding 8822C chip configuration and hardware path count are coherent.
- The table values are vendor-calibration constants with no local symbolic names, so their semantic correctness depends on the original Realtek table contract and the parser's condition encoding.

## Risks

- This chunk starts inside an active RF A branch body. Without the previous chunk, the opening condition for lines 11731-11779 is unresolved; interpreting those first writes as unconditional would be wrong.
- This chunk ends inside an RF B branch body. Lines 21774-21779 begin a conditional block whose remaining writes and closing markers are in the next chunk.
- The RF A/RF B boundary is inside this range. A merge step must preserve that `rtw8822c_rf_a[]` closes at line 21352 and that `rtw8822c_rf_b[]` starts at line 21356; treating the whole chunk as one array would misrepresent both descriptors.
- Conditional marker words look like normal `u32` constants. Any report or transformation that counts all pairs as direct register writes will overstate writes and ignore branch pruning.
- The high repetition of condition blocks makes manual edits risky. A one-word insertion/deletion can shift the parser's two-word tile alignment, leading to wrong RF register programming at runtime.
- RF writes are hardware-sensitive and include delays. Removing `0x0FE`/`0xFFE` pseudo-address entries or reordering bank/index/data sequences can alter timing or write to the wrong RF bank.
- The visible RF path mapping is counterintuitive: `rtw8822c.c` lists B before A in `.rf_tbl`. Cross-file summaries must avoid assuming array declaration order matches load order.

## Unresolved Cross-Chunk References

- The declaration and early contents of `rtw8822c_rf_a[]` are before line 11731. The active condition context for the first entries in this chunk must be recovered from the previous chunk.
- The full `rtw8822c_rf_b[]` body and its `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B)` descriptor are after line 21779. The RF B table is only partially visible here.
- The final meaning of the hardware constants needs the surrounding Realtek RF table specification or later per-file synthesis; this chunk exposes patterns and consumers but not symbolic hardware field names.
- Full initialization ordering also depends on other tables in this file (`rtw8822c_mac`, `rtw8822c_bb`, `rtw8822c_agc`, RFK/DPK tables) and on the 8822C power-on path in `rtw8822c.c`.
