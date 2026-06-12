# Chunk Research: chunk_dbe343edc819_0007

Source: `sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`
Line range: 49283-57142

## Scope

This chunk begins inside the `rtw89_8852c_txpwr_lmt_ru_5g` initializer, covers the complete `rtw89_8852c_txpwr_lmt_ru_6g` initializer, and then reaches the exported table wrapper objects at the end of the file. The last visible line is only the first field of `rtw89_8852c_dflt_parms`; the rest of that structure is outside this chunk.

## APIs and exported objects

- Completes the static 5 GHz OFDMA/RU transmit-power limit array `rtw89_8852c_txpwr_lmt_ru_5g`, whose declaration starts at line 47415 outside this chunk.
- Defines the static 6 GHz OFDMA/RU transmit-power limit array:
  `rtw89_8852c_txpwr_lmt_ru_6g[RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][NUM_OF_RTW89_REG_6GHZ_POWER][RTW89_6G_CH_NUM]`.
- Exports PHY table descriptors declared in `rtw8852c_table.h`:
  `rtw89_8852c_phy_bb_table`, `rtw89_8852c_phy_bb_gain_table`, `rtw89_8852c_phy_radioa_table`, `rtw89_8852c_phy_radiob_table`, and `rtw89_8852c_phy_nctl_table`.
- Defines the static by-rate power wrapper `rtw89_8852c_byr_table`, which points at `rtw89_8852c_txpwr_byrate`, records its `ARRAY_SIZE`, and uses `rtw89_phy_load_txpwr_byrate` as the loader callback.
- Exports `rtw89_8852c_trk_cfg`, a `struct rtw89_txpwr_track_cfg` binding all 2 GHz, 5 GHz, 6 GHz, path A/B, CCK, positive-temperature, and negative-temperature delta swing-index tables.
- Exports `rtw89_8852c_tssi_dbw_table`, a `struct rtw89_phy_tssi_dbw_table` with four band-edge rows: `RTW89_TSSI_BANDEDGE_FLAT`, `LOW`, `MID`, and `HIGH`.
- Starts exported `rtw89_8852c_dflt_parms` and shows `.byr_tbl = &rtw89_8852c_byr_table`; the band-rule and TX-shape fields are initialized after this chunk.

## Data and state

The visible 5 GHz RU limit tail uses sparse designated initializers over RU index, transmit-chain count, regulatory domain, and 5 GHz channel index. The values are `s8` regulatory power caps. `127` appears throughout as a sentinel-like unrestricted/invalid/not-applicable cap used by the surrounding rtw89 power-limit machinery; negative values appear in the 6 GHz table.

The 6 GHz RU table is the dominant state in this chunk. It is indexed by RU size, NTX, regulatory domain, 6 GHz power type, and 6 GHz channel index. Early entries for `RTW89_WW` populate both 6 GHz power-type indices `0` and `1`; later entries cover named regulatory domains such as `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_QATAR`, `RTW89_UK`, and `RTW89_THAILAND`. Many unsupported combinations are explicitly set to `127`, while allowed combinations use small negative limits such as `-40`, `-18`, `-16`, `-14`, `-12`, `-10`, or `0`.

The exported `struct rtw89_phy_table` wrappers are metadata, not register data themselves. They point to static register arrays from earlier file regions, set `n_regs` with `ARRAY_SIZE`, and set `rf_path` to either don't-care `0`, `RF_PATH_A`, or `RF_PATH_B`. The radio A/B tables also set `.config = rtw89_phy_config_rf_reg_v1`; BB, BB gain, and NCTL leave `.config` zero so callers use their default configuration path.

`rtw89_8852c_trk_cfg` is pure pointer state. It does not compute temperature compensation; it maps the generic tracking contract in `struct rtw89_txpwr_track_cfg` to chip-specific static arrays declared near lines 31408-31523.

`rtw89_8852c_tssi_dbw_table` stores fixed `u32` per-band-edge values for TSSI bandwidth/band-edge compensation. `FLAT` is all zero. `LOW`, `MID`, and `HIGH` use progressively larger hex values across 15 sub-bandwidth slots.

## Control flow

There is no executable control flow in the table initializers. Runtime behavior is indirect:

- PHY init code consumes each `struct rtw89_phy_table`, iterates `table->regs` up to `table->n_regs`, uses headline/condition selection, and applies each register through either the table-specific `.config` callback or a caller-provided default.
- RF register tables for paths A and B route through `rtw89_phy_config_rf_reg_v1`; the RF path value in the wrapper determines which radio path is configured.
- By-rate TX power loading calls `rtw89_phy_load_txpwr_byrate` through `rtw89_8852c_byr_table.load`, which iterates the by-rate config table and writes decoded byte fields into `rtwdev->byr`.
- The RU limit arrays are read by the power-limit selection path via `rtw89_rfe_parms` band rules. This chunk only shows the start of the default RFE parameter object, so the visible connection is the by-rate table pointer; the actual `.rule_6ghz.lmt_ru` link to `rtw89_8852c_txpwr_lmt_ru_6g` appears after the requested range.

## Dependencies

- Type and dimension definitions come from rtw89 core/PHY headers: `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_rfe_parms`, `struct rtw89_txpwr_track_cfg`, `struct rtw89_phy_tssi_dbw_table`, `RTW89_RU_NUM`, `RTW89_NTX_NUM`, `RTW89_REGD_NUM`, `RTW89_5G_CH_NUM`, `RTW89_6G_CH_NUM`, and `NUM_OF_RTW89_REG_6GHZ_POWER`.
- Regulatory-domain enum constants used as designated indices include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, `RTW89_UK`, `RTW89_MEXICO`, `RTW89_UKRAINE`, `RTW89_CHILE`, `RTW89_QATAR`, and `RTW89_THAILAND`.
- PHY table wrappers depend on static arrays defined before this chunk: `rtw89_8852c_phy_bb_regs`, `rtw89_8852c_phy_bb_reg_gain`, `rtw89_8852c_phy_radioa_regs`, `rtw89_8852c_phy_radiob_regs`, and `rtw89_8852c_phy_nctl_regs`.
- The tracking config depends on `_txpwr_track_delta_swingidx_*` arrays from the earlier thermal tracking section.
- The default RFE parameters depend on power tables declared in earlier chunks and, after this range, bind them into the public `rtw89_8852c_dflt_parms` object.

## Risks

- The chunk starts mid-array. Reviewers cannot validate the full `rtw89_8852c_txpwr_lmt_ru_5g` dimensions, opening values, or declaration from this range alone.
- Sparse designated initializers leave unspecified cells zero-initialized. For `s8` regulatory limits, an unintended missing entry can silently become `0`, which is very different from the common `127` sentinel-like value or the negative 6 GHz caps.
- The table shape relies on enum ordinals and macro dimensions matching the generated data. Any enum reorder or dimension change can compile while changing semantic lookup results if designated indices remain in range.
- The 6 GHz table has an extra power-type dimension. Swapping or misinterpreting the `[0]` and `[1]` 6 GHz power-class indices would apply wrong RU limits without local control-flow evidence.
- Regulatory values are dense and repetitive; copy-generation mistakes are hard to detect by inspection. The tables also mix positive 5 GHz caps, negative 6 GHz caps, and `127` entries, so validation should be domain-aware.
- `rtw89_8852c_dflt_parms` is only partially visible. Any report limited to this chunk cannot prove that the 2/5/6 GHz rules and TX-shape pointers are correctly wired.

## Unresolved cross-chunk references

- Declaration and earlier body of `rtw89_8852c_txpwr_lmt_ru_5g` start before line 49283 and must be checked in the previous chunk.
- `rtw89_8852c_dflt_parms` continues after line 57142; the rule pointers to `rtw89_8852c_txpwr_lmt_2g`, `rtw89_8852c_txpwr_lmt_ru_2g`, `rtw89_8852c_txpwr_lmt_5g`, `rtw89_8852c_txpwr_lmt_ru_5g`, `rtw89_8852c_txpwr_lmt_6g`, `rtw89_8852c_txpwr_lmt_ru_6g`, `rtw89_8852c_tx_shape_lmt`, and `rtw89_8852c_tx_shape_lmt_ru` are outside this chunk.
- The actual register data arrays referenced by the exported PHY table wrappers are all earlier in the file and not visible here.
- Runtime consumers in `phy.c`, `fw.c`, and chip setup code determine how these objects are selected and applied; this chunk only defines the data objects and pointers.
