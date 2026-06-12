# Chunk Research: chunk_98cf7e50888d_0007

Source: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852a_table.c`
Line range: 45618-51011

## Scope

This chunk is the final data-and-export section of `rtw8852a_table.c`. It starts inside the already-open `rtw89_8852a_txpwr_lmt_5g` initializer, completes that 5 GHz non-RU regulatory power-limit table, defines the full 2.4 GHz and 5 GHz RU power-limit tables, and finishes by exporting the static table descriptors used by the RTW8852A chip definition.

The chunk contains no executable functions. Runtime behavior is data-driven through exported `const` objects and static arrays consumed by common RTW89 PHY/RFE code and RTW8852A RFK code.

## APIs And Exported Objects

Visible exported objects:

- `rtw89_8852a_phy_bb_table`: `struct rtw89_phy_table` wrapping `rtw89_8852a_phy_bb_regs` with `rf_path = 0` because BB programming is not RF-path-specific.
- `rtw89_8852a_phy_radioa_table`: `struct rtw89_phy_table` wrapping `rtw89_8852a_phy_radioa_regs` for `RF_PATH_A`.
- `rtw89_8852a_phy_radiob_table`: `struct rtw89_phy_table` wrapping `rtw89_8852a_phy_radiob_regs` for `RF_PATH_B`.
- `rtw89_8852a_phy_nctl_table`: `struct rtw89_phy_table` wrapping `rtw89_8852a_phy_nctl_regs` with no path-specific RF path.
- `rtw89_8852a_trk_cfg`: `struct rtw89_txpwr_track_cfg` that binds temperature/power tracking delta swing-index arrays for 2G CCK, 2G non-CCK, and 5G path A/B subbands.
- `rtw89_8852a_dflt_parms`: `struct rtw89_rfe_parms` that binds by-rate power data and 2G/5G regulatory limit tables into the default RFE parameter set.

Visible static objects:

- `rtw89_8852a_txpwr_lmt_ru_2g`: RU transmit-power limits indexed by `[ru][ntx][regulatory_domain][2g_channel_index]`.
- `rtw89_8852a_txpwr_lmt_ru_5g`: RU transmit-power limits indexed by `[ru][ntx][regulatory_domain][5g_channel_index]`.
- `rtw89_8852a_byr_table`: static `struct rtw89_txpwr_table` pointing at `rtw89_8852a_txpwr_byrate`, with loader `rtw89_phy_load_txpwr_byrate`.

The header `rtw8852a_table.h` declares the exported objects, and `rtw8852a.c` installs them into the chip-info structure through `.bb_table`, `.rf_table`, `.nctl_table`, and `.dflt_parms`.

## Table Content And State

The 5 GHz non-RU power-limit table in this chunk is an `s8` multidimensional initializer with designated entries over bandwidth, transmit-chain count, rate-section limit category, beamforming state, regulatory domain, and 5 GHz channel index. The chunk begins at line 45618 inside the `RTW89_WW` entries and continues through many domain-specific entries including `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_UKRAINE`, `RTW89_MEXICO`, `RTW89_CN`, `RTW89_QATAR`, and `RTW89_UK`, closing at line 47901.

`rtw89_8852a_txpwr_lmt_ru_2g` covers RU limits for 2.4 GHz channels. It includes world-wide defaults first, then regulatory-domain overrides. Values are sparse by design: unspecified elements remain zero from static initialization, and common PHY lookup code treats zero as "fall back to the WW entry" for the same channel index.

`rtw89_8852a_txpwr_lmt_ru_5g` covers RU limits for 5 GHz channel indexes. Like the 2G RU table, it is sparse and uses designated indexes rather than dense positional initialization. Repeated values encode per-domain caps across specific 5 GHz channel indexes. Large `127` entries appear frequently; based on the surrounding RTW89 power-limit code this acts as a very high signed 8-bit cap or sentinel-like permissive value, but the exact semantic label is defined outside this chunk.

The final `rtw89_8852a_dflt_parms` object wires these arrays into the RFE state:

- `.byr_tbl` points to `rtw89_8852a_byr_table`.
- `.rule_2ghz.lmt` points to `rtw89_8852a_txpwr_lmt_2g`.
- `.rule_2ghz.lmt_ru` points to `rtw89_8852a_txpwr_lmt_ru_2g`.
- `.rule_5ghz.lmt` points to `rtw89_8852a_txpwr_lmt_5g`.
- `.rule_5ghz.lmt_ru` points to `rtw89_8852a_txpwr_lmt_ru_5g`.

No dynamic state is mutated in this chunk. All objects are `const` or static `const` and are intended to live in read-only data.

## Control Flow

There is no local branching or function control flow in the chunk. The effective runtime flow is external:

1. RTW8852A chip setup references the exported PHY table descriptors.
2. Common table-loading code iterates `struct rtw89_phy_table` descriptors and writes the referenced register arrays to BB/RF/NCTL hardware.
3. Core RFE setup selects default parameters because RTW8852A has no visible `rfe_parms_conf` override in the inspected consumer.
4. `rtw89_load_txpwr_table()` loads the by-rate table via `rtw89_8852a_byr_table.load`.
5. `rtw89_phy_read_txpwr_limit()` and `rtw89_phy_read_txpwr_limit_ru()` index the `lmt` and `lmt_ru` arrays by current band, bandwidth or RU, number of TX chains, rate/BF category for non-RU limits, regulatory domain, and channel index. If a regulatory-domain entry is zero, the lookup falls back to `RTW89_WW`.
6. RTW8852A TSSI tracking code selects arrays from `rtw89_8852a_trk_cfg` according to subband and RF path.

## Dependencies

Compile-time type and dimension dependencies:

- `core.h`: `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_rfe_parms`, `RTW89_2G_CH_NUM`, `RTW89_5G_CH_NUM`, `RTW89_RU_NUM`, `RTW89_NTX_NUM`, `RTW89_REGD_NUM`, regulatory-domain enum values, RF path constants, and bandwidth/rate dimensions.
- `phy.h`: `struct rtw89_txpwr_track_cfg`, `rtw89_phy_load_txpwr_byrate()`, and tracking array shape expectations.
- Earlier portions of `rtw8852a_table.c`: register arrays, by-rate table, non-RU 2G table, the start of the non-RU 5G table, and all delta swing-index arrays.
- `rtw8852a_table.h`: external declarations for the exported objects.
- `rtw8852a.c`: chip-info integration of PHY tables and default RFE parameters.
- `phy.c`: runtime lookup and fallback behavior for non-RU and RU power limits.
- `rtw8852a_rfk.c`: temperature/TSSI tracking use of `rtw89_8852a_trk_cfg`.

## Risks

- The chunk starts mid-initializer. Any per-table interpretation of early dimensions for `rtw89_8852a_txpwr_lmt_5g` depends on the declaration and earlier entries immediately before this chunk.
- Sparse designated initializers rely on zero as meaningful "not provided/fallback" data. Accidentally changing a zero into a small nonzero cap, or vice versa, changes regulatory behavior.
- RU table dimensions must stay exactly aligned with `struct rtw89_txpwr_rule_2ghz` and `struct rtw89_txpwr_rule_5ghz`; mismatched enum sizes or channel-index mappings would silently index the wrong regulatory limits.
- Values are regulatory-sensitive transmit power limits. Incorrect entries can cause underpowered operation or regulatory noncompliance.
- `127` values need consistent interpretation by consumers. If treated as an actual high cap rather than a sentinel, later min/offset conversion behavior matters.
- Exported wrapper objects reference many arrays outside this chunk. A rename or signature change in earlier chunks would break these final link points.

## Unresolved Cross-Chunk References

- The declaration and earlier body of `rtw89_8852a_txpwr_lmt_5g` begin before line 45618.
- `rtw89_8852a_txpwr_lmt_2g` is referenced by `rtw89_8852a_dflt_parms` but defined earlier.
- `rtw89_8852a_txpwr_byrate` is referenced by `rtw89_8852a_byr_table` but defined earlier.
- `rtw89_8852a_phy_bb_regs`, `rtw89_8852a_phy_radioa_regs`, `rtw89_8852a_phy_radiob_regs`, and `rtw89_8852a_phy_nctl_regs` are referenced by exported PHY descriptors but defined earlier.
- `_txpwr_track_delta_swingidx_*` arrays are referenced by `rtw89_8852a_trk_cfg` but defined earlier.
- The exact meaning of power units and special high values such as `127` is established by shared PHY/RFE conversion code and possibly firmware expectations outside this chunk.
