## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

This chunk is almost entirely static calibration/configuration data for the Realtek RTW8852C wireless driver. It defines register-write tables, PHY/NCTL setup data, transmit-power-by-rate tables, thermal power tracking deltas, transmit shaping limits, and large regulatory transmit-power limit matrices.

Important visible symbols include `rtw89_8852c_phy_nctl_regs[]`, a `struct rtw89_reg2_def` register/value table for PHY NCTL initialization. It contains ordinary register writes such as `0x8000`, `0x8010`, `0x81xx/0x82xx`, large zero-filled/configured regions from roughly `0x9500` through `0xa35c`, and a dense instruction-like block from `0x8500` through `0x9208`. The preceding visible data is the tail of another register table, ending with sentinel-like writes such as `{0x0FE, 0x00000063}`; its symbol name is not visible in this chunk.

`rtw89_8852c_txpwr_byrate[]` provides per-rate transmit power offsets/configuration using `struct rtw89_txpwr_byrate_cfg`. The fields are not defined here, but entries encode grouped rate ranges and packed per-rate values such as `0x50505050`, `0x44484c50`, and zeroed groups.

The `_txpwr_track_delta_swingidx_*` arrays define signed swing-index correction curves for temperature/power tracking. Variants are split by band (`2g`, `5g`, `6g`), RF path or group (`a`, `b`, CCK A/B), and polarity (`_p`, `_n`). The shared `DELTA_SWINGIDX_SIZE` dependency fixes each curve length, visibly 30 entries.

`rtw89_8852c_tx_shape_lmt` and `rtw89_8852c_tx_shape_lmt_ru` encode transmit shaping limits by band, shaping mode, regulatory domain, and RU case. They depend on regulatory enum constants such as `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_CN`, `RTW89_UK`, and dimensions like `RTW89_BAND_NUM`, `RTW89_RS_TX_SHAPE_NUM`, and `RTW89_REGD_NUM`.

`rtw89_8852c_txpwr_lmt_2g` and the beginning of `rtw89_8852c_txpwr_lmt_5g` are large sparse multidimensional `s8` tables indexed by bandwidth, number of transmit chains, rate-section limit, beamforming state, regulatory domain, and channel index. Values look like quarter-dB or driver-specific power units; `127` appears repeatedly as a special limit/disabled/unbounded marker, but its exact meaning is not defined in this chunk.

Integration role: these tables are firmware/PHY-facing constants for RTW8852C bring-up, calibration, regulatory power enforcement, and rate-dependent TX power selection. They are data-only and rely on external table walkers and enum definitions elsewhere in the driver.

Risks and study notes: the tables are highly index-sensitive; changing enum order, dimension macros, channel maps, or sentinel semantics would silently corrupt behavior. Regulatory values are dense and safety-critical, so edits require source provenance and hardware/regulatory validation. The repeated register sequences and opaque packed fields are not self-describing; study should focus on the consumers of `rtw89_reg2_def`, `rtw89_txpwr_byrate_cfg`, and the TX power limit dimensions before modifying any values.
