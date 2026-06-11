## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852b_table.c`

This chunk is almost entirely static calibration/configuration data for the Realtek `rtw89` 8852B wireless PHY and transmit power logic. It starts in the middle of a prior register/value table, then defines several visible tables used to initialize PHY/NCTL state and constrain TX power by rate, band, chain/path, regulatory domain, bandwidth, and channel.

Important visible symbols:

- `rtw89_8852b_phy_nctl_regs`: `static const struct rtw89_reg2_def[]` containing register/value pairs for PHY NCTL initialization. It programs low addresses like `0x8000` through `0x82e4`, clears large contiguous address ranges (`0x8d00` through `0x94bc`, `0xa220` through `0xa7bc`), then writes what looks like NCTL instruction/data memory around `0x8500` to `0x8cb4`.
- `rtw89_8852b_txpwr_byrate`: `static const struct rtw89_txpwr_byrate_cfg[]` with compact per-rate packed power values such as `0x50505050`, `0x484c5050`, and `0x34383c40`.
- `_txpwr_track_delta_swingidx_*`: signed `s8` delta swing index tables split by band/path/polarity, e.g. `5gb_n`, `5gb_p`, `5ga_n`, `5ga_p`, `2gb_n`, `2gb_p`, CCK-specific `2g_cck_*`. These depend on `DELTA_SWINGIDX_SIZE` for 5G matrix widths.
- `rtw89_8852b_tx_shape_lmt` and `rtw89_8852b_tx_shape_lmt_ru`: regulatory transmit-shape limit tables indexed by band, shape/RU mode, and regulatory domain.
- `rtw89_8852b_txpwr_lmt_2g`: large sparse designated-initializer table indexed by 2G bandwidth, NTX count, rate-section limit, beamforming flag, regulatory domain, and 2G channel. The chunk ends while this table is still in progress.

Dependencies visible by use include kernel integer aliases `u8`/`s8`, structs `rtw89_reg2_def` and `rtw89_txpwr_byrate_cfg`, and many `RTW89_*` dimension and regulatory macros such as `RTW89_BAND_NUM`, `RTW89_REGD_NUM`, `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CHILE`, `RTW89_UKRAINE`, `RTW89_MEXICO`, `RTW89_CN`, `RTW89_QATAR`, and `RTW89_UK`.

Integration role: these tables are not executable driver logic themselves, but they are ABI-like hardware data: callers elsewhere in the driver will consume them to write exact register sequences and apply regulatory/power constraints. The sparse designated initializers make the array indices part of the contract with shared `rtw89` enums.

Risks and study notes:

- The register tables are brittle: a single wrong address/value pair can silently change RF/PHY behavior.
- The many condition-looking entries in the preceding table (`0x80010000`, `0x90020000`, `0xA0000000`, `0xB0000000`, etc.) likely rely on a table interpreter; changing ordering may matter.
- Dimension macros must match the initializer shapes. Enum reordering for regulatory domains or rate sections would reinterpret existing values.
- `127` appears frequently as an explicit TX power table value; treat it as meaningful data, not filler.
- The chunk is partial, so the full symbol set, includes, exports, and final references are not visible here.
