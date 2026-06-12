# Chunk Research: chunk_d08fe21b45aa_0002

Source: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8851b_table.c`  
Line range: 8989-14916

## Scope Summary

This chunk is the final portion of the RTL8851B table source. It starts in the last entries of the default 5 GHz RU transmit-power-limit table, then defines the complete RFE type-2 transmit-power tables for 2 GHz and 5 GHz, both non-RU and RU forms. It ends by publishing the chip-table descriptors consumed by the RTL8851B chip descriptor and rtw89 PHY/power setup paths.

The chunk is data-heavy and contains no executable functions. Its behavioral effect comes from static and exported constant structures whose pointers are consumed elsewhere:

- `rtw89_8851b_txpwr_lmt_2g_type2`
- `rtw89_8851b_txpwr_lmt_5g_type2`
- `rtw89_8851b_txpwr_lmt_ru_2g_type2`
- `rtw89_8851b_txpwr_lmt_ru_5g_type2`
- `rtw89_8851b_phy_bb_table`
- `rtw89_8851b_phy_bb_gain_table`
- `rtw89_8851b_phy_radioa_table`
- `rtw89_8851b_phy_nctl_table`
- `rtw89_8851b_trk_cfg`
- `rtw89_8851b_dflt_parms`
- `rtw89_8851b_rfe_parms_conf`

The static type-2 by-rate wrapper `rtw89_8851b_byr_table_type2` and static `rtw89_8851b_rfe_parms_type2` are private glue used only through `rtw89_8851b_rfe_parms_conf`.

## APIs And Exported Data

The exported API surface is a set of `extern` objects declared by `rtw8851b_table.h`:

- `rtw89_8851b_phy_bb_table`, `rtw89_8851b_phy_bb_gain_table`, `rtw89_8851b_phy_radioa_table`, and `rtw89_8851b_phy_nctl_table` are `struct rtw89_phy_table` descriptors. Each binds a register-array symbol from earlier chunks to its element count and RF path/config callback metadata.
- `rtw89_8851b_trk_cfg` is a `struct rtw89_txpwr_track_cfg` that publishes temperature delta swing-index arrays from earlier chunks to RTL8851B RFK code.
- `rtw89_8851b_dflt_parms` is the default `struct rtw89_rfe_parms`. It references default by-rate, 2 GHz/5 GHz non-RU power limits, 2 GHz/5 GHz RU power limits, and shared TX shape tables from earlier chunks.
- `rtw89_8851b_rfe_parms_conf` is a null-terminated `struct rtw89_rfe_parms_conf` array with one explicit entry mapping efuse `rfe_type == 2` to `rtw89_8851b_rfe_parms_type2`.

The non-exported but important local data in this chunk is:

- `rtw89_8851b_txpwr_lmt_2g_type2`: `s8` power limits indexed as `[2G bandwidth][NTX][rate-section limit][beamforming][regulatory domain][2G channel index]`.
- `rtw89_8851b_txpwr_lmt_5g_type2`: `s8` power limits indexed as `[5G bandwidth][NTX][rate-section limit][beamforming][regulatory domain][5G channel index]`.
- `rtw89_8851b_txpwr_lmt_ru_2g_type2`: `s8` RU power limits indexed as `[RU size][NTX][regulatory domain][2G channel index]`.
- `rtw89_8851b_txpwr_lmt_ru_5g_type2`: `s8` RU power limits indexed as `[RU size][NTX][regulatory domain][5G channel index]`.
- `rtw89_8851b_byr_table` and `rtw89_8851b_byr_table_type2`: `struct rtw89_txpwr_table` wrappers that pair earlier by-rate arrays with `rtw89_phy_load_txpwr_byrate`.

The `127` values repeated throughout these tables are sentinel-like high limits in this driver family: callers treat table values as signed power-limit values, convert them through the chip's TX power factors, then clamp with SAR and TPE constraints. Sparse designated initializers leave unspecified entries at zero; the reader path treats zero as "fall back to world-wide (`RTW89_WW`) regulatory entry" for the same index.

## Control Flow

There are no branches or loops in this source slice itself. Runtime control flow is pointer-driven:

1. `rtw8851b.c` installs this chunk's exported table pointers into the RTL8851B chip info: BB, BB gain, RF path A, NCTL, default RFE parameters, and RFE-parameter override configuration.
2. Core setup calls `rtw89_core_setup_rfe_parms()`, which compares efuse `rfe_type` against `chip->rfe_parms_conf`.
3. If `rfe_type == 2`, setup selects `rtw89_8851b_rfe_parms_type2`; otherwise it falls back to `rtw89_8851b_dflt_parms`.
4. The selected RFE parameters are optionally passed through firmware override loading via `rtw89_load_rfe_data_from_fw()`.
5. `rtw89_load_txpwr_table()` loads the selected by-rate table through its `.load` callback, `rtw89_phy_load_txpwr_byrate()`.
6. Channel power programming later calls RTL8851B `set_txpwr`, which reaches generic helpers for by-rate, offset, TX shape, non-RU power limit, and RU power limit programming.
7. Generic power limit readers index into the selected `rfe_parms->rule_2ghz`, `rule_5ghz`, `lmt`, and `lmt_ru` pointers. If a regulatory-domain cell is zero, they retry the `RTW89_WW` cell.

The PHY register descriptor flow is separate:

1. `rtw89_phy_init_bb_reg()` selects firmware-provided BB tables when present, otherwise `chip->bb_table` and `chip->bb_gain_table`, which point to this chunk's descriptors.
2. `rtw89_phy_init_rf_reg()` iterates RF paths and uses `chip->rf_table[RF_PATH_A]`, which points to `rtw89_8851b_phy_radioa_table`; this descriptor sets `.config = rtw89_phy_config_rf_reg_v1`.
3. `rtw89_phy_init_rf_nctl()` uses `chip->nctl_table`, which points to `rtw89_8851b_phy_nctl_table`.
4. The generic table initializer handles conditional PHY table headlines from earlier table arrays, then writes or queues register operations through the selected config callback.

## State And Data Shape

All objects in this chunk are immutable global constants. State is external: efuse RFE type, selected `rtwdev->rfe_parms`, firmware table overrides, current channel, regulatory domain, SAR/TPE constraints, and thermal calibration state.

The type-2 RFE data mirrors the default RFE data shape:

- Non-RU 2 GHz table covers `RTW89_2G_BW_NUM`, `RTW89_NTX_NUM`, `RTW89_RS_LMT_NUM`, `RTW89_BF_NUM`, `RTW89_REGD_NUM`, and `RTW89_2G_CH_NUM`.
- Non-RU 5 GHz table covers `RTW89_5G_BW_NUM`, `RTW89_NTX_NUM`, `RTW89_RS_LMT_NUM`, `RTW89_BF_NUM`, `RTW89_REGD_NUM`, and `RTW89_5G_CH_NUM`.
- RU 2 GHz and 5 GHz tables cover `RTW89_RU_NUM`, `RTW89_NTX_NUM`, regulatory domains, and band-specific channel-index arrays.
- Regulatory domains visible in designated initializers include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, and `RTW89_UK`.

The final descriptors intentionally keep BB, BB gain, and NCTL `.rf_path = 0` with comments marking the path as don't-care. RF radio table path is explicit `RF_PATH_A`, consistent with RTL8851B being a single-path chip in this table file.

## Dependencies

This chunk depends on symbols defined earlier in the same file:

- Register arrays: `rtw89_8851b_phy_bb_regs`, `rtw89_8851b_phy_bb_reg_gain`, `rtw89_8851b_phy_radioa_regs`, `rtw89_8851b_phy_nctl_regs`.
- By-rate arrays: `rtw89_8851b_txpwr_byrate`, `rtw89_8851b_txpwr_byrate_type2`.
- Thermal tracking arrays: `_txpwr_track_delta_swingidx_5ga_n`, `_txpwr_track_delta_swingidx_5ga_p`, `_txpwr_track_delta_swingidx_2ga_n`, `_txpwr_track_delta_swingidx_2ga_p`, `_txpwr_track_delta_swingidx_2g_cck_a_n`, `_txpwr_track_delta_swingidx_2g_cck_a_p`.
- Default power/shape tables: `rtw89_8851b_txpwr_lmt_2g`, `rtw89_8851b_txpwr_lmt_5g`, `rtw89_8851b_txpwr_lmt_ru_2g`, `rtw89_8851b_txpwr_lmt_ru_5g`, `rtw89_8851b_tx_shape_lmt`, and `rtw89_8851b_tx_shape_lmt_ru`.

It also depends on shared rtw89 types, constants, and loaders:

- `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_rfe_parms`, and `struct rtw89_rfe_parms_conf` from `core.h`.
- Dimension constants such as `RTW89_2G_BW_NUM`, `RTW89_5G_BW_NUM`, `RTW89_NTX_NUM`, `RTW89_RS_LMT_NUM`, `RTW89_BF_NUM`, `RTW89_REGD_NUM`, `RTW89_RU_NUM`, `RTW89_2G_CH_NUM`, and `RTW89_5G_CH_NUM`.
- Regulatory-domain enum values and RF path constants such as `RF_PATH_A`.
- `ARRAY_SIZE`.
- Loader/config callbacks `rtw89_phy_load_txpwr_byrate` and `rtw89_phy_config_rf_reg_v1`.

External consumers visible from cross-references include:

- `rtw8851b.c`, which installs exported table descriptors and RFE parameters into the chip info and reads TX shape data through `rtwdev->rfe_parms`.
- `core.c`, which selects default or type-2 RFE parameters based on efuse RFE type and loads the by-rate table.
- `phy.c`, which consumes selected RFE rule pointers for non-RU/RU power-limit reads and consumes PHY table descriptors for BB/RF/NCTL initialization.
- `rtw8851b_rfk.c`, which uses `rtw89_8851b_trk_cfg` to pick thermal swing tables by subband.

## Risks And Edge Cases

- The requested range starts at line 8989, inside `rtw89_8851b_txpwr_lmt_ru_5g` rather than at that array's declaration. The chunk therefore only sees the final tail of the default 5 GHz RU table, mostly entries for RU index `2`, NTX index `1`, and high 5 GHz channel indices set to `127`.
- The table dimensions are enforced only by C array typing and designated initializer bounds. There is no runtime validation that regulatory, channel, bandwidth, rate-section, or RU enum values passed by callers remain in range.
- Zero is overloaded by the generic TX power readers as a missing regulatory-domain entry that triggers fallback to `RTW89_WW`. Any legitimate zero-limit requirement would be indistinguishable from an absent entry in these tables.
- The static type-2 tables are reachable only if `rtw89_8851b_rfe_parms_conf` remains null-terminated. Removing the final `{}` would let the selector walk past the table.
- Because `rtw89_8851b_rfe_parms_type2` reuses the same TX shape tables as the default RFE parameters, type-2 RFE changes affect by-rate and power-limit data but not TX-shape data.
- `rtw89_8851b_phy_radioa_table` uses `rtw89_phy_config_rf_reg_v1`; a mismatch between the radio register array format in earlier chunks and this config callback would affect RF initialization.
- Repeated `127` cells can mask accidental missing-specific-regdomain entries because they will not trigger the zero fallback path and may behave as effectively non-restrictive limits after later clamping.
- The chunk's final exported objects bind to arrays defined earlier. A merge or generation error in previous chunks can silently misconfigure all descriptors here even if this chunk compiles.

## Unresolved Cross-Chunk References

- Full semantics of the default tables are unresolved here because this chunk begins in the tail of `rtw89_8851b_txpwr_lmt_ru_5g`; its declaration and earlier values are in the previous chunk.
- Register-table contents for BB, BB gain, RF radio A, and NCTL are outside this range; this chunk only exposes their descriptor wrappers.
- The by-rate payload arrays for default and type-2 RFE are outside this range; this chunk only wraps them in `struct rtw89_txpwr_table`.
- Thermal delta swing-index arrays are outside this range; this chunk only publishes their pointers through `rtw89_8851b_trk_cfg`.
- The enum ordering and physical channel-index mapping behind `RTW89_2G_CH_NUM` and `RTW89_5G_CH_NUM` are defined elsewhere. Correct interpretation of indices such as 0, 13, 45, or 52 depends on those mappings.
- The unit conversion for raw `s8` table values depends on chip power factors in `rtw8851b.c` and generic helpers in `phy.c`; the raw table numbers should not be read directly as final dBm limits without that context.
