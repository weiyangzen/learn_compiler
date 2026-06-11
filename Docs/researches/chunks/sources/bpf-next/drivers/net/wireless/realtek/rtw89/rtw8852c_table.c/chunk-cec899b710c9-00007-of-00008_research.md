## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

This chunk is a data-heavy portion of the Realtek `rtw89` RTL8852C wireless PHY table source. It primarily defines transmit power limit tables and exposes several `const` table descriptors consumed by the rtw89 PHY/RF configuration path.

Purpose:
- Provides regulatory/channel-indexed transmit power limit data for RTL8852C, including 6 GHz RU power limits.
- Publishes PHY register table descriptors for BB, BB gain, RF path A/B, and NCTL programming.
- Publishes transmit power by-rate table metadata, transmit power tracking configuration, and TSSI DBW band-edge compensation data.

Important symbols and configuration:
- `rtw89_8852c_txpwr_lmt_ru_6g`: static signed 8-bit multidimensional 6 GHz RU transmit power limit table indexed by:
  - `RTW89_RU_NUM`
  - `RTW89_NTX_NUM`
  - `RTW89_REGD_NUM`
  - `NUM_OF_RTW89_REG_6GHZ_POWER`
  - `RTW89_6G_CH_NUM`
- Regulatory domains visible include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_QATAR`, `RTW89_UK`, and `RTW89_THAILAND`.
- `127` is used repeatedly as a sentinel-like table value in power limit data, while valid limits include negative and positive signed values.
- `rtw89_8852c_phy_bb_table`, `rtw89_8852c_phy_bb_gain_table`, `rtw89_8852c_phy_radioa_table`, `rtw89_8852c_phy_radiob_table`, and `rtw89_8852c_phy_nctl_table` wrap raw register arrays into `struct rtw89_phy_table`.
- RF tables bind `rf_path` to `RF_PATH_A` / `RF_PATH_B` and set `.config = rtw89_phy_config_rf_reg_v1`.
- `rtw89_8852c_byr_table` binds `rtw89_8852c_txpwr_byrate` to `rtw89_phy_load_txpwr_byrate`.
- `rtw89_8852c_trk_cfg` maps band/path/sign-specific delta swing index arrays into `struct rtw89_txpwr_track_cfg`.
- `rtw89_8852c_tssi_dbw_table` begins TSSI band-edge DBW data for flat/low/mid/high cases; the chunk ends mid-initializer.

Dependencies:
- Relies on rtw89 core PHY types/macros such as `struct rtw89_phy_table`, `struct rtw89_txpwr_table`, `struct rtw89_txpwr_track_cfg`, `struct rtw89_phy_tssi_dbw_table`, `ARRAY_SIZE`, RF path constants, TSSI band-edge constants, regulatory enums, and PHY loader/config functions.
- Depends on large register and calibration arrays defined elsewhere in the same file or prior chunks, such as `rtw89_8852c_phy_bb_regs`, `rtw89_8852c_phy_radioa_regs`, and `_txpwr_track_delta_swingidx_*`.

Integration role:
- This file acts as static calibration/configuration data for the RTL8852C device support path.
- The exported `const` descriptors are likely referenced by chip-info or PHY initialization code to program BB/RF registers, load transmit power tables, and configure power tracking/TSSI behavior.
- The regulatory power tables are ABI-adjacent in practice: incorrect constants can affect wireless compliance, device range, and calibration behavior even though they are compiled C data.

Risks:
- Dense designated initializers are hard to audit manually; off-by-one indexes or wrong regulatory-domain entries can silently alter power behavior.
- The `127` value appears special, so consumers must consistently interpret it; treating it as a normal dBm-like value would be dangerous.
- Sparse array initialization means unspecified cells default to zero, which may be meaningful and risky if a missing explicit entry was intended to be disabled.
- Table dimensions must stay synchronized with enum counts and channel-index definitions; enum growth can change layout expectations.
- Signed `s8` storage constrains values to `-128..127`, making `127` a natural sentinel but also the maximum representable signed value.

Study notes:
- Read the loader functions next, especially `rtw89_phy_load_txpwr_byrate` and the consumers of `txpwr_lmt_ru_6g`, to confirm unit scaling and sentinel handling.
- Map the numeric channel indexes (`0`, `2`, `4`, ..., `119`) to actual 6 GHz channel/group definitions before changing entries.
- Compare regulatory rows in groups; many entries are repeated, so generator provenance or table-generation scripts would be useful if available.
- Treat this chunk as partial: the TSSI DBW table continues beyond the provided text, and earlier table declarations are not visible here.
