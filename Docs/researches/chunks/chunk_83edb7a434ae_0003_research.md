# Chunk Research: chunk_83edb7a434ae_0003

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822c_table.c`  
Line range: 21780-33745

## Scope

This chunk is a middle slice of the `static const u32 rtw8822c_rf_b[]` radio-table initializer. The table begins at line 21356 and is exported as `rtw8822c_rf_b_tbl` by `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B)` at line 39822, so both requested boundaries fall inside the same oversized RF path B data object.

The chunk contains no C functions, local variables, structs, loops, or direct calls. Its operational content is a stream of 32-bit words interpreted by the common rtw88 PHY table parser as either conditional table markers or RF register address/data pairs. The visible data programs RTL8822C RF path B and is heavily repetitive across package/cut/RFE condition combinations.

## APIs And Data Defined

No new standalone API symbol is declared inside this line range. The visible data contributes to the enclosing API symbol:

- `rtw8822c_rf_b[]`: static `u32` array containing conditional RF configuration entries for path B.
- `rtw8822c_rf_b_tbl`: generated later by `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B)`, outside this chunk, exposing the array through the generic `struct rtw_table` interface.

The declaration macro resolves through `RTW_DECL_TABLE_PHY_COND_CORE` in `phy.h` to a `struct rtw_table` with:

- `.data = rtw8822c_rf_b`
- `.size = ARRAY_SIZE(rtw8822c_rf_b)`
- `.parse = rtw_parse_tbl_phy_cond`
- `.do_cfg = rtw_phy_cfg_rf`
- `.rf_path = RF_PATH_B`

The visible RF register address words are mostly selector/data-port style writes:

- `0x033` and `0x03F` dominate the range, appearing as paired selector and value writes for many indexed RF settings.
- `0x03E` and `0x030` appear in large repeated programming blocks around the middle/later part of the chunk.
- `0x0EF` gates or selects RF pages/banks before and after repeated indexed writes.
- Less frequent RF addresses include `0x063`, `0x0EE`, `0x0FE`, `0x08A`, `0x08B`, `0x061`, `0x062`, and `0x01B`.

The condition marker families visible in this chunk include `0x8f000000`, `0x9f000001`, `0x91000001`, `0x91000002`, `0x92000001`, `0x92000002`, `0x93000001` through `0x93000006`, `0x93000015`, `0x93000016`, `0x94000001` through `0x94000006`, `0x94000015`, `0x94000016`, `0x95000001` through `0x95000006`, `0x95000015`, `0x95000016`, plus `0xA0000000` and `0xB0000000`. These are not RF register writes; they are parsed as positive/negative condition tiles by `rtw_parse_tbl_phy_cond`.

## Control Flow

There is no native C control flow in this chunk. Runtime control flow is supplied by `rtw_parse_tbl_phy_cond()` in `phy.c`.

The parser views the `u32` array as `union phy_table_tile` entries. Each tile is either:

- a `struct phy_cfg_pair` with `{ addr, data }`, or
- a packed condition tile containing `struct rtw_phy_cond` and `struct rtw_phy_cond2`.

Condition words with `pos` set update the pending positive condition, and following words with `neg` set cause `check_positive()` to compare that condition against `rtwdev->hal.phy_cond` and `rtwdev->hal.phy_cond2`. If the condition matches, subsequent address/data pairs are applied until another condition branch changes the parser state. `BRANCH_IF`, `BRANCH_ELIF`, `BRANCH_ELSE`, and `BRANCH_ENDIF` are encoded in the condition word bitfields, not as C statements in this file.

When a visible address/data pair is selected, `rtw_phy_cfg_rf()` applies it to RF path B through:

- `rtw_write_rf(rtwdev, RF_PATH_B, addr, RFREG_MASK, data)`
- a `udelay(1)` after normal RF writes

The special RF delay addresses handled by `rtw_phy_cfg_rf()` are `0xffe` and `0xfe`. This chunk contains a visible `0x0FE` pair, which is address `0xfe` in numeric terms if parsed as a normal pair, so it would trigger the `usleep_range(100, 110)` delay path rather than an RF write. The line range does not show `0xffe`.

Within the requested range, the data stream proceeds through repeated conditional blocks:

- The opening lines continue a pre-existing indexed `0x033`/`0x03F` programming sequence that began before line 21780.
- Lines around 22554, 23333, 24111, 24889, 25667, 26445, 30960, 32013, 32406, and 33123 show `0xA0000000`/`0xB0000000` branch delimiters or else/endif-style condition markers between repeated groups.
- Around lines 26550-31107, the chunk contains long per-condition blocks that program many `0x033` indices with `0x03E` and `0x03F` values, using the same broad condition family.
- Around lines 31176-32013, the chunk switches to shorter condition blocks using `0x030` writes after setup writes to `0x0EF`.
- Around lines 32433-33745, the visible block returns to compact `0x033`/`0x03F` indexed tables for multiple condition variants.

## State And Data Effects

The chunk has no software-side mutable state of its own. Its effects occur only when the enclosing table is loaded through `rtw_load_table()`.

At runtime, selected entries write RTL8822C RF path B state. The visible register writes appear to configure indexed RF calibration/configuration values, page/bank selection through `0x0EF`, and repeated per-condition tables for hardware cuts, packages, interfaces, and RFE variants. Because `rtw_phy_cfg_rf()` writes with `RFREG_MASK`, each selected address/data pair is a full masked RF-register write as understood by the rtw88 RF access layer.

The parser carries condition state across the linear array. That matters at this chunk's boundaries:

- The chunk starts mid-block, after a condition and several register writes that began in the previous chunk.
- The chunk ends on a complete condition marker line for `0x95000005` but before the register writes guarded by that marker, so the actual effects of that final visible condition are outside this chunk.

## Dependencies

- `rtw8822c_table.c` includes `rtw8822c.h` and `rtw8822c_table.h`, which make the table declarations visible to the RTL8822C driver.
- `rtw8822c_table.h` declares `extern const struct rtw_table rtw8822c_rf_b_tbl`.
- `phy.h` defines `RTW_DECL_TABLE_RF_RADIO()` and the `RTW_DECL_TABLE_PHY_COND_CORE()` initializer used later to turn `rtw8822c_rf_b[]` into a loadable `struct rtw_table`.
- `main.h` defines `struct rtw_table`, `rtw_load_table()`, `struct rtw_phy_cond`, `struct rtw_phy_cond2`, and branch constants used by the parser.
- `phy.c` provides `rtw_parse_tbl_phy_cond()`, `check_positive()`, and `rtw_phy_cfg_rf()`.
- Driver initialization paths load RF tables from `rtwdev->chip->rf_tbl[rf_path]`; for RTL8822C, the path B entry resolves to `rtw8822c_rf_b_tbl` outside this chunk.
- Hardware semantics for RF addresses such as `0x033`, `0x03E`, `0x03F`, `0x0EF`, and `0x030` are not defined in this C file. They depend on Realtek RTL8822C RF register documentation and the rtw88 RF access backend.

## Risks And Invariants

- The table must remain an even sequence of 32-bit words because `rtw_parse_tbl_phy_cond()` treats pairs of `u32` values as one parser tile.
- Condition marker words must not be mistaken for register address/data pairs. A malformed `pos`/`neg` bit pattern can change parser state and cause a large block of RF writes to be skipped or applied to the wrong hardware variant.
- The repeated condition families are easy to corrupt by copy/paste or generator drift. A wrong suffix such as `0x93000005` versus `0x95000005` can silently select the wrong package/RFE/cut-specific values.
- Indexed writes to `0x033` followed by data writes to `0x03E` or `0x03F` appear order-sensitive. Reordering or deleting selector writes can redirect subsequent data to the wrong RF index.
- Page/bank writes to `0x0EF` bracket many groups. Missing restoration to `0x00000000` or using the wrong page value can make later RF writes target an unintended register page.
- Delay pseudo-register handling is parser-dependent. A visible `0x0FE` pair is handled specially by `rtw_phy_cfg_rf()`; treating it as an ordinary RF register write in another parser would change timing and behavior.
- This is RF path B only. Assuming symmetry with `rtw8822c_rf_a[]` without checking path-specific values risks breaking antenna-chain calibration or receive/transmit path setup.
- Since the source is generated-style numeric data, ordinary compiler type checking cannot validate the hardware meaning of values such as `0x000FF3A0`, `0x000773E8`, `0x0002C010`, or `0x00000CF7`.

## Unresolved Cross-Chunk References

- The declaration of `rtw8822c_rf_b[]`, its initial unconditional RF setup, and early condition blocks are before line 21780.
- The active condition and selector/data sequence at the start of this chunk begins in the previous chunk; line 21780 is not a logical table boundary.
- The condition marker at line 33745 is visible, but its guarded RF writes begin after this chunk.
- The rest of `rtw8822c_rf_b[]`, its closing brace, and `RTW_DECL_TABLE_RF_RADIO(rtw8822c_rf_b, B)` are after this chunk.
- The corresponding RF path A table `rtw8822c_rf_a[]` is outside this range and is needed to compare path A/path B differences.
- The chip-info assignment that associates RTL8822C RF path B with `rtw8822c_rf_b_tbl` is outside this source slice.
- Exact meanings of the condition words require the runtime `rtwdev->hal.phy_cond` and `phy_cond2` values, which are populated elsewhere from interface, cut, package, platform, and RFE information.
