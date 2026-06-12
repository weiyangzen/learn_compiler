# Chunk Research: chunk_431dc4acd8ae_0003

Source: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`
Line range: 16051-22927

## Scope

This chunk covers the tail of the RTL8852B 2 GHz transmit-power limit table, the complete 5 GHz transmit-power limit table, the complete 2 GHz and 5 GHz RU transmit-power limit tables, and the final exported table descriptor objects for PHY register loading, transmit-power tracking, and default RFE power parameters. The chunk is almost entirely static data; the only executable behavior visible here is through function pointers embedded in descriptors.

## APIs And Exported Data

- `rtw89_8852b_txpwr_lmt_2g` is a file-local `s8` multidimensional table declared before this chunk and closed at line 16926. The visible portion assigns regulatory/channel power limits for 2 GHz combinations indexed as bandwidth, number of TX paths, rate section, beamforming state, regulatory domain, and 2 GHz channel index.
- `rtw89_8852b_txpwr_lmt_5g` is a file-local `s8` table at lines 16929-19571, indexed as bandwidth, TX path count, rate section, beamforming state, regulatory domain, and 5 GHz channel index.
- `rtw89_8852b_txpwr_lmt_ru_2g` is a file-local `s8` table at lines 19573-20668, indexed as RU type, TX path count, regulatory domain, and 2 GHz channel index.
- `rtw89_8852b_txpwr_lmt_ru_5g` is a file-local `s8` table at lines 20670-22857, indexed as RU type, TX path count, regulatory domain, and 5 GHz channel index.
- `rtw89_8852b_phy_bb_table`, `rtw89_8852b_phy_bb_gain_table`, `rtw89_8852b_phy_radioa_table`, `rtw89_8852b_phy_radiob_table`, and `rtw89_8852b_phy_nctl_table` are externally visible `struct rtw89_phy_table` descriptors at lines 22859-22889. They expose earlier static register arrays and their `ARRAY_SIZE()` counts to chip setup code.
- `rtw89_8852b_byr_table` is a file-local `struct rtw89_txpwr_table` descriptor at lines 22891-22896. It wraps the earlier `rtw89_8852b_txpwr_byrate` table and uses `rtw89_phy_load_txpwr_byrate` as its loader callback.
- `rtw89_8852b_trk_cfg` is an externally visible `struct rtw89_txpwr_track_cfg` at lines 22898-22911. It points to earlier static delta-swing index arrays for 2 GHz, 5 GHz, CCK, path A, path B, positive thermal delta, and negative thermal delta cases.
- `rtw89_8852b_dflt_parms` is an externally visible `struct rtw89_rfe_parms` at lines 22913-22927. It connects by-rate power, 2 GHz/5 GHz legacy power limits, 2 GHz/5 GHz RU power limits, and transmit-shape limits into the generic RFE power-parameter interface.

These external symbols are declared in `rtw8852b_table.h` and selected by `rtw8852b.c` chip metadata through `.bb_table`, `.bb_gain_table`, `.rf_table`, `.nctl_table`, and `.dflt_parms`.

## Control Flow

There are no functions, branches, or loops implemented directly in this chunk. Runtime control flow is data-driven through generic RTW89 subsystems:

- During PHY initialization, `rtw89_phy_init_bb_reg()`, `rtw89_phy_init_rf_reg()`, and RF NCTL initialization select these `struct rtw89_phy_table` descriptors from chip metadata unless firmware element overrides are present. Generic register initialization then iterates `table->regs` for `table->n_regs`, honors PHY headline conditions, and applies the descriptor's RF path and config callback.
- The radio A and radio B table descriptors set `.config = rtw89_phy_config_rf_reg_v1`, so RF register entries use the RF-specific config path. BB, BB gain, and NCTL descriptors leave `.config` unset here because their callers provide the appropriate generic BB/gain configuration callback.
- Transmit-power by-rate initialization uses `rtw89_8852b_dflt_parms.byr_tbl`. The wrapped loader function iterates the earlier by-rate config entries and writes decoded byte fields into `rtwdev->byr`.
- `rtw89_phy_read_txpwr_limit()` reads `.rule_2ghz.lmt` or `.rule_5ghz.lmt` using the same index order defined by these arrays: `bw`, `ntx`, `rs`, `bf`, `regd`, `ch_idx`. If a regulatory-domain-specific value is zero, the generic reader falls back to `RTW89_WW` for that channel.
- `rtw89_phy_read_txpwr_limit_ru()` reads `.lmt_ru` using `ru`, `ntx`, `regd`, and `ch_idx`, again falling back to world-wide (`RTW89_WW`) entries when a selected regulatory value is zero.
- RFK/TSSI thermal tracking code consumes `rtw89_8852b_trk_cfg` by selecting path-specific delta-swing arrays based on subband and RF path.

## State And Data Semantics

All data in this chunk is `const` and read-only after load. It contributes to driver state indirectly by seeding register writes, by-rate power tables, power-limit calculations, and thermal compensation decisions.

The table dimensions rely on constants from `core.h`: 14 2 GHz channel indices, 53 5 GHz channel indices, 2 TX path-count states, 2 beamforming states, regulatory domains such as `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_UKRAINE`, `RTW89_MEXICO`, `RTW89_CN`, `RTW89_QATAR`, and `RTW89_UK`, and RU types `RTW89_RU26` through `RTW89_RU106_26`.

The visible data uses designated initializers rather than dense positional lists. Unspecified elements are zero-initialized by C. In the generic power readers, zero can be meaningful as a missing domain-specific entry because it triggers fallback to the `RTW89_WW` value. The value `127` appears widely in this chunk and should be treated as a table sentinel or encoded limit value according to the generic RTW89 power-limit interpretation, not as an ordinary low transmit-power value. The visible 2 GHz tail has values from 34 to 127, the complete 5 GHz limit table has values from 4 to 127, the 2 GHz RU table has values from 0 to 127, and the 5 GHz RU table has values from 1 to 127.

## Dependencies

- Includes and type definitions come from earlier file context and headers: `phy.h`, `reg.h`, `rtw8852b_table.h`, and `core.h`.
- PHY table descriptors depend on earlier arrays outside this chunk: `rtw89_8852b_phy_bb_regs`, `rtw89_8852b_phy_bb_reg_gain`, `rtw89_8852b_phy_radioa_regs`, `rtw89_8852b_phy_radiob_regs`, and `rtw89_8852b_phy_nctl_regs`.
- The by-rate descriptor depends on earlier `rtw89_8852b_txpwr_byrate` data and the generic `rtw89_phy_load_txpwr_byrate()` loader.
- The thermal tracking descriptor depends on earlier `_txpwr_track_delta_swingidx_*` arrays.
- `rtw89_8852b_dflt_parms` depends on `rtw89_8852b_tx_shape_lmt` and `rtw89_8852b_tx_shape_lmt_ru`, which are defined before this chunk, plus the four power-limit tables visible or partially visible here.
- Runtime consumers include generic PHY initialization in `phy.c`, chip metadata in `rtw8852b.c`, firmware element override/patching paths in `fw.c`, and RTL8852B RF calibration/thermal tracking in `rtw8852b_rfk.c`.

## Risks

- The large designated-initializer tables are regulatory and hardware calibration data. A single index typo can silently affect one country, channel, RU, beamforming, or TX-path combination.
- The array dimensions must stay exactly aligned with enum ordering in `core.h`. The regulatory enum explicitly warns not to insert or reorder values in the middle; this chunk's designated initializers depend on that stability.
- Zero-initialized holes are semantically risky because generic readers may treat zero as "try world-wide fallback." Accidental omission may therefore look valid at compile time while changing runtime limits.
- `127` appears frequently and likely represents a special or permissive encoded limit. Any downstream code that treats these `s8` values as plain dBm without understanding RTW89 encoding could misinterpret the table.
- `rtw89_8852b_dflt_parms` leaves 6 GHz and differentiated-antenna (`rule_da_*`) fields unset. That is consistent with an RTL8852B 2 GHz/5 GHz default configuration, but any future generic code must continue to handle null/zero rule pointers when the chip lacks those features.
- The descriptor objects expose earlier static arrays by pointer. If earlier chunks change array names, element types, or dimensions, the final descriptors here will either fail to compile or, worse, compile with mismatched semantic expectations if only values change.

## Unresolved Cross-Chunk References

- The start of `rtw89_8852b_txpwr_lmt_2g` is outside this chunk at lines 14738-16050, so this report only covers its later regulatory/channel assignments and closure.
- The meanings of by-rate entries, transmit-shape tables, and delta-swing arrays are defined before line 16051 and are only referenced by descriptors in this chunk.
- Register-table contents for BB, BB gain, RF path A, RF path B, and NCTL are all defined before this chunk. This chunk only publishes descriptors that point at them.
- The precise semantic interpretation of `127`, scaling factors, SAR clamping, and final transmit-power unit conversion is in generic RTW89 PHY/FW code and chip metadata outside this file chunk.
