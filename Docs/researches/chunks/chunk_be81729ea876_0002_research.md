# Chunk Research: chunk_be81729ea876_0002

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`
Line range: 8073-16050

## Scope

This chunk is a middle slice of the Realtek RTW89 RTL8852B generated/static PHY and power table file. It starts inside `rtw89_8852b_phy_radiob_regs`, contains the end of that RF path-B register table, then contains the full `rtw89_8852b_phy_nctl_regs` table, the full TX power by-rate table, the complete visible TX power tracking swing-index tables, TX shape limit tables, and the beginning of `rtw89_8852b_txpwr_lmt_2g`.

The range is almost entirely declarative data. There are no functions or local executable statements in this chunk, but the data is consumed by PHY initialization, RF register programming, TSSI tracking, by-rate TX power loading, and regulatory power limit selection elsewhere in the driver.

## APIs And Data Defined

- `rtw89_8852b_phy_radiob_regs[]` is already open when this chunk begins. The visible portion is a large `struct rtw89_reg2_def` array of RF path-B address/data pairs and conditional table control entries. It closes at line 13249.
- `rtw89_8852b_phy_nctl_regs[]` is fully visible from lines 13251-14572. It is another `struct rtw89_reg2_def` array, but its addresses are normal NCTL/BB-style register offsets around `0x8000`-`0x8cb4`, rather than RF register addresses.
- `rtw89_8852b_txpwr_byrate[]` is fully visible from lines 14574-14599. Each `struct rtw89_txpwr_byrate_cfg` row encodes band, NSS, rate section, starting rate index, byte count, and packed power data.
- `_txpwr_track_delta_swingidx_*` arrays are fully visible from lines 14601-14667. They provide signed 30-step thermal compensation curves for 5 GHz path/B and path/A variants, 2 GHz OFDM variants, and 2 GHz CCK variants.
- `rtw89_8852b_tx_shape_lmt` is fully visible from lines 14670-14708. It is indexed as `[RTW89_BAND_NUM][RTW89_RS_TX_SHAPE_NUM][RTW89_REGD_NUM]`.
- `rtw89_8852b_tx_shape_lmt_ru` is fully visible from lines 14710-14736. It is indexed as `[RTW89_BAND_NUM][RTW89_REGD_NUM]`.
- `rtw89_8852b_txpwr_lmt_2g` starts at line 14739 and continues beyond this chunk. The visible portion covers the declaration and early designated initializers for `[RTW89_2G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM][RTW89_BF_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]`.

The visible regulatory constants in the 2 GHz limit subsection include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_UKRAINE`, `RTW89_MEXICO`, `RTW89_CN`, `RTW89_QATAR`, and `RTW89_UK`.

## Control Flow

This chunk contains no direct runtime branches, loops, or calls, but several encoded table values drive control flow in consumers:

- RF and NCTL arrays are wrapped later in `struct rtw89_phy_table` objects. `rtw89_8852b_phy_radiob_table` uses `RF_PATH_B` and `rtw89_phy_config_rf_reg_v1`; `rtw89_8852b_phy_nctl_table` uses the generic BB/NCTL initialization path.
- `rtw89_phy_init_reg()` walks `struct rtw89_phy_table` arrays, first selecting a matching headline by RFE/CV metadata, then interpreting branch/check/end opcodes embedded in the high bits of `reg->addr`. Entries that do not decode as control conditions are passed to the table's config callback.
- The visible RF-B table includes many high-bit pseudo-addresses such as `0x80010000`, `0x900...`, `0xA0000000`, `0xB0000000`, and `0x40000000`. These are not ordinary RF addresses in the table walker; they are condition/control markers used by the PHY package interpreter.
- RF writes for the path-B table go through `rtw89_phy_config_rf_reg_v1()`, which writes `reg->addr` and `reg->data` with `RFREG_MASK` and skips firmware RF-register storage for addresses below `0x100`.
- The by-rate table is consumed by `rtw89_phy_load_txpwr_byrate()`, which iterates rows, unpacks `cfg->data` one byte at a time for `cfg->len` bytes, and writes signed raw by-rate power values into `rtwdev->byr[cfg->band][0]` at `cfg->shf + i`.
- The thermal swing-index arrays are referenced later by `rtw89_8852b_trk_cfg` and consumed by TSSI/RFK code. Those consumers assume `DELTA_SWINGIDX_SIZE == 30` for the fixed-length 5 GHz tables and clamp to the final entry when the requested thermal delta exceeds the table.
- The TX shape and TX power limit tables are referenced later by `rtw89_8852b_dflt_parms`. Runtime regulatory/channel/power code indexes them rather than iterating sequentially through this source order.

## State And Data Effects

- The chunk itself defines static constant data and has no mutable state.
- RF-B table entries configure RTL8852B RF path-B state during PHY/RF initialization: synthesizer, gain, calibration, channel-dependent, and RFE/CV-dependent register values are encoded as address/data pairs.
- NCTL entries configure baseband/NCTL state through register writes in the `0x8000` range. The visible pattern includes bulk NCTL program values and final toggles around `0x8080`/`0x8088`.
- By-rate rows initialize per-band raw TX power offsets for CCK/OFDM/MCS/HEDCM/OFFSET-style rate sections. Packed words such as `0x50505050`, `0x484c5050`, and `0x34383c40` become byte-sized entries after unpacking.
- Thermal tracking arrays define compensation deltas for path A/path B and positive/negative temperature movement. Some 2 GHz negative tables contain zero or negative values, while positive tables increase gradually; these values directly affect generated TSSI compensation tables.
- TX shape limit tables encode regulatory shaping limits. For visible rows, FCC/IC/MEXICO are commonly assigned nonzero shape indexes, while many other regulatory domains stay at zero.
- The visible 2 GHz TX power limit entries populate per-channel limits for world-wide defaults and early regulatory-domain-specific limits. Values such as `127` appear as sentinel/high-limit style entries in some channel/regulatory combinations, while normal limits are small signed `s8` values stored as quarter-dBm-style driver units by convention.

## Dependencies

- This file includes `phy.h`, `reg.h`, and `rtw8852b_table.h`. The relevant local types are `struct rtw89_reg2_def`, `struct rtw89_phy_table`, `struct rtw89_txpwr_byrate_cfg`, `struct rtw89_txpwr_track_cfg`, and `struct rtw89_rfe_parms`.
- `RTW89_*` dimension and enum constants come primarily from `core.h` and `phy.h`, including `DELTA_SWINGIDX_SIZE`, `RTW89_BAND_NUM`, `RTW89_REGD_NUM`, `RTW89_2G_BW_NUM`, `RTW89_NTX_NUM`, `RTW89_RS_LMT_NUM`, `RTW89_BF_NUM`, and `RTW89_2G_CH_NUM`.
- PHY table walking and register writes are implemented in `sources/linux/drivers/net/wireless/realtek/rtw89/phy.c`, especially `rtw89_phy_init_reg()`, `rtw89_phy_config_rf_reg_v1()`, and `rtw89_phy_load_txpwr_byrate()`.
- Temperature compensation consumers are in `phy.c` generic TSSI support and chip-specific RFK code such as `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_rfk.c`.
- The exported table objects at the end of this file, outside this chunk, connect the chunk data to the chip descriptor: `rtw89_8852b_phy_radiob_table`, `rtw89_8852b_phy_nctl_table`, `rtw89_8852b_trk_cfg`, and `rtw89_8852b_dflt_parms`.
- Regulatory-domain meanings depend on `regd.c` and the `RTW89_REGD_NUM` enum ordering. A designated initializer uses the enum value directly, so changing enum order or count affects this table's shape.

## Risks And Invariants

- The RF-B table must remain ordered. It contains selector writes and conditional package markers interleaved with data writes; reordering a visually repetitive block can program the wrong RF page/channel/RFE branch.
- Chunk-local parsing cannot treat every high address as a real hardware register. Some values are branch/headline/check markers interpreted by `rtw89_phy_init_reg()`.
- `rtw89_8852b_phy_radiob_regs[]` begins before this chunk. The first visible line is an array element, not a declaration, so a standalone syntax or completeness check on this chunk will fail unless it accounts for the previous chunk.
- `rtw89_8852b_txpwr_lmt_2g` continues after this chunk. The final visible line stops mid regulatory/channel sequence at `[0][0][2][0][RTW89_FCC][11] = 54,`; later channels and subsequent dimensions are outside the range.
- The by-rate packed data depends on `len` not exceeding the number of meaningful bytes in `data`, and on `shf + len` staying within the selected rate-section storage. The compiler checks only the struct fields, not semantic bounds.
- The swing-index tables must match `DELTA_SWINGIDX_SIZE`. The 5 GHz arrays declare that size explicitly, while the 2 GHz arrays are plain `s8[]` pointers later assigned into `rtw89_8852b_trk_cfg`; consumers still index them as 30-step tables.
- Designated initializers in the TX power limit tables intentionally leave many combinations as zero. A zero may mean a real limit for some bands/channels or simply an unspecified table cell depending on the consuming policy, so missing initializer detection needs domain knowledge.
- The regulatory power limit values are compliance-sensitive. A one-cell error can affect allowed TX power for a specific bandwidth, antenna count, rate section, beamforming mode, regulatory domain, and channel.
- `127` values in `s8` limit tables are likely sentinel/high-cap values in this driver convention. Treating them as ordinary dBm-like limits during conversion or validation would be misleading.

## Unresolved Cross-Chunk References

- The declaration and first part of `rtw89_8852b_phy_radiob_regs[]` are before line 8073. This chunk cannot fully identify the RF-B table's initial headline entries or early path-B register setup.
- The exported `struct rtw89_phy_table`, `struct rtw89_txpwr_track_cfg`, and `struct rtw89_rfe_parms` objects that publish these static arrays are near lines 22859-22927, outside this chunk.
- The remainder of `rtw89_8852b_txpwr_lmt_2g` after line 16050 is outside this chunk, including completion of the current FCC channel block and all later 2 GHz limit combinations.
- The 5 GHz TX power limit table, 2 GHz/5 GHz RU limit tables, and the close of `rtw89_8852b_dflt_parms` are outside this chunk, so the full default power policy cannot be reconstructed from this slice alone.
- Exact semantic names for numeric RF register addresses such as `0x03F`, `0x1003F`, and `0x10033` require RF register definitions or vendor table documentation not visible in this chunk.
- The firmware override path can replace some static tables through `rtwdev->fw.elm_info`; whether this static data is used at runtime depends on firmware-provided table availability outside this source slice.
