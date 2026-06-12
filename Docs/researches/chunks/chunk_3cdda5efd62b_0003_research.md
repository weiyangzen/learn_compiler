# Chunk Research: chunk_3cdda5efd62b_0003

Source path: `sources/linux/drivers/net/wireless/realtek/rtw88/rtw8814a_table.c`
Line range: 20495-23930

## Scope

This chunk is the tail of the 8814A table source. It begins in the middle of the `rtw8814a_txpwr_lmt_type7[]` TX power limit table, completes that table, defines the full `rtw8814a_txpwr_lmt_type8[]` table, defines six TX power tracking table sets, and ends with 8814A power-sequence command arrays plus the exported card enable/disable flow lists.

The code is almost entirely static or exported constant data. There are no functions or branches defined directly in this range, but the data controls regulatory TX power limits, thermal power tracking swing-table selection, and hardware power-on/power-off sequencing.

## APIs And Data Defined

- `RTW_DECL_TABLE_TXPWR_LMT(rtw8814a_txpwr_lmt_type7)` at line 21422 exports `rtw8814a_txpwr_lmt_type7_tbl` as a `struct rtw_table` with `.parse = rtw_parse_tbl_txpwr_lmt`.
- `static const struct rtw_txpwr_lmt_cfg_pair rtw8814a_txpwr_lmt_type8[]` spans lines 21424-22397 and is exported through `RTW_DECL_TABLE_TXPWR_LMT(rtw8814a_txpwr_lmt_type8)` at line 22399.
- Each TX power limit row has the shape `{ regd, band, bw, rs, ch, txpwr_lmt }`, matching `struct rtw_txpwr_lmt_cfg_pair` in `phy.h`. Values are later parsed into `hal->tx_pwr_limit_2g` or `hal->tx_pwr_limit_5g`.
- The visible tail of `rtw8814a_txpwr_lmt_type7[]` covers numerous 2.4 GHz and 5 GHz regulatory/bandwidth/rate-section/channel combinations. The chunk does not include that table's declaration or first rows.
- `rtw8814a_txpwr_lmt_type8[]` is a complete table in this chunk. It heavily uses `46` as the configured limit, with `63` appearing at many upper-channel or CCK/edge entries. Since the chip's `max_power_index` is `0x3f`, `63` behaves as the unclamped maximum/index value in the generic parser.
- Default power tracking tables are defined at lines 22401-22603: 5 GHz path groups D/C/B/A, positive and negative variants, plus 2.4 GHz OFDM and CCK path arrays for RF paths A-D.
- Type-specific power tracking table sets are defined for type0, type2, type5, type7, and type8 at lines 22604-23575. Each set has the same shape: 5 GHz 3-row arrays per path and direction, 2.4 GHz OFDM arrays per path and direction, and 2.4 GHz CCK arrays per path and direction.
- Exported `struct rtw_pwr_track_tbl` objects are defined at lines 22561, 22764, 22967, 23170, 23373, and 23576. These objects wire the path/rate/channel arrays into named fields such as `.pwrtrk_5ga_p`, `.pwrtrk_2gb_n`, and `.pwrtrk_2g_cckd_p`.
- Power-sequence command arrays are defined at lines 23619-23917:
  - `init_power_on_8814a[]`
  - `trans_carddis_to_cardemu_8814a[]`
  - `trans_cardemu_to_act_8814a[]`
  - `trans_act_to_cardemu_8814a[]`
  - `trans_cardemu_to_carddis_8814a[]`
- The exported flow lists at lines 23919-23930 are:
  - `card_enable_flow_8814a[] = { init_power_on_8814a, trans_carddis_to_cardemu_8814a, trans_cardemu_to_act_8814a, NULL }`
  - `card_disable_flow_8814a[] = { trans_act_to_cardemu_8814a, trans_cardemu_to_carddis_8814a, NULL }`

## Control Flow

There is no direct executable control flow in this chunk. Runtime control is data-driven through generic rtw88 helpers:

1. TX power limit tables are wrapped by `RTW_DECL_TABLE_TXPWR_LMT`, which creates `struct rtw_table` descriptors.
2. The selected RFE definition supplies one such table as `.txpwr_lmt_tbl`.
3. `rtw_load_table()` calls the table parser, `rtw_parse_tbl_txpwr_lmt()`.
4. The parser iterates every `rtw_txpwr_lmt_cfg_pair`, maps channels to internal 2G/5G indices, clamps the signed limit to the chip max power index, fills the corresponding HAL limit array, fills missing regulatory domains from alternatives or WW, and cross-references 5 GHz HT/VHT rate-section limits where one side remains at max.

Thermal power tracking is also data-driven:

1. The selected RFE definition supplies a `struct rtw_pwr_track_tbl`.
2. `rtw_phy_config_swing_table()` chooses 2.4 GHz CCK tables when `tx_rate <= DESC_RATE11M`, 2.4 GHz OFDM tables for higher 2.4 GHz rates, and one of three 5 GHz table rows for 5 GHz channel groups.
3. The function maps RF path A/B/C/D to the corresponding A/B/C/D table pointers in the exported object.

Power sequencing is interpreted by `rtw_pwr_seq_parser()` through the chip's `.pwr_on_seq` and `.pwr_off_seq` pointers:

1. Enable flow starts with a USB-only initialization write to `0x10c2`, moves from card-disabled to card-emulation state, then from card-emulation to active state.
2. Disable flow moves from active to card-emulation state, then card-emulation to card-disabled state.
3. Each sequence is an ordered list of `WRITE`, `POLLING`, `DELAY`, and final `END` commands. The final exported flow arrays are NULL-terminated.

## State And Data Effects

- TX power limit rows affect `struct rtw_hal` TX power limit state after parsing. For 2.4 GHz channels, limits are written to `hal->tx_pwr_limit_2g[regd][bw][rs][ch_idx]`; for 5 GHz, they are written to `hal->tx_pwr_limit_5g[regd][bw][rs][ch_idx]`.
- The parser also updates the WW regulatory domain entry to the minimum of the existing WW value and each parsed value. This makes every row able to narrow worldwide fallback limits.
- Power tracking arrays are immutable lookup data. Consumers store pointers to these arrays in `struct rtw_swing_table`; later thermal tracking logic uses the selected positive/negative arrays to choose TX swing compensation values.
- Power-sequence arrays mutate hardware state through MMIO writes/polls/delays when interpreted. Most commands target `RTW_PWR_ADDR_MAC`; some are gated to USB or PCI via `RTW_PWR_INTF_USB_MSK` and `RTW_PWR_INTF_PCI_MSK`.
- Important register effects visible in the power sequences include writes to low MAC/system control addresses such as `0x0005`, `0x0006`, `0x0007`, `0x0008`, `0x0012`, `0x0015`, `0x0023`, `0x0041`, `0x0042`, `0x0046`, `0x004e`, `0x0062`, `0x0066`, `0x0070`, `0x0071`, `0x0080`, `0x0081`, `0x0091`, `0x00f0`, `0x0301`, `0x0c00`, `0x0e00`, `0x1002`, and `0x10c2`.

## Dependencies

- `rtw8814a_table.h` declares the exported symbols from this chunk: TX power limit table descriptors, power tracking tables, and card power flow arrays.
- `phy.h` defines `struct rtw_txpwr_lmt_cfg_pair` and `RTW_DECL_TABLE_TXPWR_LMT`.
- `main.h` defines `struct rtw_pwr_track_tbl`, `RTW_PWR_TRK_TBL_SZ`, `RTW_PWR_TRK_5G_NUM`, `RTW_PWR_TRK_5G_1/2/3`, `struct rtw_pwr_seq_cmd`, power command opcodes, interface masks, cut masks, and address base constants.
- `rtw8814a.c` uses `rtw8814a_txpwr_lmt_type0_tbl`, `rtw8814a_txpwr_lmt_type1_tbl`, `rtw8814a_rtw_pwrtrk_type0_tbl`, and `rtw8814a_rtw_pwrtrk_tbl` in the visible RFE definitions, and uses `card_enable_flow_8814a`/`card_disable_flow_8814a` in `rtw8814a_hw_spec`.
- The type2/type5/type7/type8 TX power limit and power tracking exports are declared in the table header, but no in-range consumer was visible in the checked `rtw8814a.c` RFE table. They may be intended for additional RFE definitions, downstream variants, or future cross-file use.
- `phy.c` supplies `rtw_parse_tbl_txpwr_lmt()` and `rtw_phy_config_swing_table()`, which give semantics to the TX power limit rows and power tracking tables.
- `mac.c` and `rtw88xxa.c` call `rtw_pwr_seq_parser()` on the chip power sequence pointers during power transitions.
- Channel indexing for TX power limits depends on `rtw_channel_idx_5g[]` in `phy.c`; 2.4 GHz channels are converted as `channel - 1`.

## Risks And Invariants

- The requested range starts at line 20495 inside `rtw8814a_txpwr_lmt_type7[]`. Any analysis of type7 coverage is incomplete without the preceding chunk that contains the declaration and early rows.
- TX power limit rows must keep all six fields in the correct order. A swapped `band`, `bw`, `rs`, or `ch` value can still compile but program the wrong HAL power-limit slot.
- Values using `63` are significant because the 8814A chip max power index is `0x3f`; changing them can turn an effectively maximum/no-limiting entry into a real cap, or vice versa.
- 5 GHz channel numbers must be present in `rtw_channel_idx_5g[]`; otherwise `rtw_phy_set_tx_power_limit()` warns and skips the row. The visible channel set includes standard 5 GHz channels such as 36-64, 100-140, and 149-165, plus narrower entries such as 38, 42, 46, 54, 58, 62, 102, 106, 110, 118, 122, 126, 134, 151, 155, and 159.
- The power tracking table dimensions are fixed by `RTW_PWR_TRK_5G_NUM == 3` and `RTW_PWR_TRK_TBL_SZ == 30`. Each initializer must retain exactly the expected number of rows and entries, or compilation should fail or warn depending on initializer shape.
- The mapping of table names to RF paths is inverted relative to alphabetical order in the 5 GHz selection code: `pwrtrk_5ga_*` is assigned to RF path A, `5gb` to B, `5gc` to C, and `5gd` to D. The struct initializers must preserve that semantic mapping.
- Power-sequence ordering is a hardware contract. Reordering writes, polling before enabling a bit, dropping `END`, or removing the NULL flow terminator could break power-on/off or cause parser overrun.
- Interface masks are part of correctness. USB-only and PCI-only commands in `init_power_on_8814a`, `trans_carddis_to_cardemu_8814a`, and `trans_act_to_cardemu_8814a` must not be blindly applied to all transports.
- Polling commands can fail or time out in the parser if preceding writes or hardware state assumptions are wrong. The most visible polling points are `0x0006` bit 1 during card-emulation-to-active, `0x0005` bit 0 during active entry, and `0x0005` bit 1 during active-to-card-emulation.

## Unresolved Cross-Chunk References

- The declaration and first part of `rtw8814a_txpwr_lmt_type7[]` are before line 20495, so the full type7 regulatory/channel coverage cannot be verified from this chunk alone.
- Earlier TX power limit tables for default/type0/type1/type2/type3/type5 and BB power group tables are outside this chunk; comparing their RFE-specific differences requires earlier chunks.
- The exact reason the table file exports type2/type5/type7/type8 power tracking and TX power limit variants is unresolved in this chunk. The visible `rtw8814a.c` RFE definitions only select type0 and default/type1-style tables.
- Hardware register semantics for the raw power-sequence offsets are not defined here. Their names and bit meanings must be resolved from Realtek register definitions or adjacent driver code.
- The parser implementation for `rtw_pwr_seq_parser()` is outside this chunk, so timeout behavior, mask/value matching semantics, and interface/cut filtering details are external.
- The final line range ends at the end of `card_disable_flow_8814a[]`; any subsequent file-level metadata or exports are outside the requested chunk, though the source appears to end at this flow list.
