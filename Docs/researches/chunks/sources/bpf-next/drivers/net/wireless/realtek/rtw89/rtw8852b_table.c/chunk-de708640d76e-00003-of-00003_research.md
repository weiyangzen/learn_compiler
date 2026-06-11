## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`

This chunk is table-driven PHY/RF and transmit-power configuration for the Realtek RTW8852B wireless driver. It is a partial view starting inside an existing 2.4 GHz power-limit table, then defines 5 GHz power limits, RU-specific power limits, PHY register table descriptors, transmit-power tracking configuration, and default RFE parameter wiring.

Important visible symbols:

- `rtw89_8852b_txpwr_lmt_5g`: static `s8` multidimensional table indexed by bandwidth, TX chain count, rate-section limit, beamforming, regulatory domain, and 5 GHz channel index.
- `rtw89_8852b_txpwr_lmt_ru_2g`: RU transmit-power limits for 2.4 GHz, indexed by RU type, TX count, regulatory domain, and 2.4 GHz channel index.
- `rtw89_8852b_txpwr_lmt_ru_5g`: RU transmit-power limits for 5 GHz, indexed by RU type, TX count, regulatory domain, and 5 GHz channel index.
- `rtw89_8852b_phy_bb_table`, `rtw89_8852b_phy_bb_gain_table`, `rtw89_8852b_phy_radioa_table`, `rtw89_8852b_phy_radiob_table`, `rtw89_8852b_phy_nctl_table`: exported `rtw89_phy_table` descriptors wrapping earlier register arrays and sizes.
- `rtw89_8852b_byr_table`: static `rtw89_txpwr_table` binding by-rate power data to `rtw89_phy_load_txpwr_byrate`.
- `rtw89_8852b_trk_cfg`: exported transmit-power tracking config mapping band/path/sign-specific delta swing tables.
- `rtw89_8852b_dflt_parms`: exported default RFE parameter aggregate connecting by-rate table, 2 GHz/5 GHz limit tables, RU limit tables, and TX shape limit tables.

Dependencies are mostly driver-local constants and structs: `RTW89_*` table dimensions, regulatory-domain enum values such as `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_CN`, RF path constants `RF_PATH_A/B`, `ARRAY_SIZE`, and config/load callbacks such as `rtw89_phy_config_rf_reg_v1` and `rtw89_phy_load_txpwr_byrate`. Several referenced arrays are outside this chunk, including PHY register arrays, by-rate power data, delta swing tables, and TX shape limit tables.

Integration role: these constants are the data payload consumed by the rtw89 PHY/power-management code for RTW8852B. The final `rtw89_8852b_dflt_parms` is the central visible export tying regulatory power limits and shaping rules into the chip/RFE configuration path, while the `rtw89_phy_table` objects expose hardware register programming sequences for baseband, RF path A/B, gain, and NCTL setup.

Risks and maintenance notes:

- The tables are dense, regulatory-sensitive data. A wrong index or value can affect legal transmit limits or disable/over-limit specific channels.
- Sparse designated initializers imply unspecified entries default to zero; that may be meaningful, so adding dimensions or changing enum ordering is high risk.
- The repeated `127` value appears to act as a special sentinel in many restricted channel/domain positions, but its exact meaning is not defined in this chunk.
- The table dimensions must stay aligned with consumer indexing macros; mismatches would compile only if dimensions still fit but may produce wrong runtime behavior.
- Because this is static const kernel data, size and placement matter less than correctness, but large arrays still contribute to `.rodata`.

Study notes: read this file alongside the enum/dimension definitions for `RTW89_*_NUM`, regulatory-domain constants, and the PHY power-limit lookup code. For practical review, focus on how channel indices map to real 2.4/5 GHz channels, what unit the `s8` values use, and how consumers interpret `127`, zero, and missing entries.
