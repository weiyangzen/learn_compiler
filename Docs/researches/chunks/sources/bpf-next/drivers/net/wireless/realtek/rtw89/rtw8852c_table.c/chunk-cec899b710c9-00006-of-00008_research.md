## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

This chunk is almost entirely static transmit-power-limit data for the Realtek `rtw89` 8852C wireless driver. It begins in the middle of a large designated initializer, closes that table, then defines 2.4 GHz and starts 5 GHz RU-specific power-limit tables.

Important visible symbols:

- `rtw89_8852c_txpwr_lmt_ru_2g`
  - Type: `static const s8`
  - Dimensions: `[RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_2G_CH_NUM]`
  - Stores per-RU, per-transmit-chain-count, per-regulatory-domain, per-2G-channel power limits.
- `rtw89_8852c_txpwr_lmt_ru_5g`
  - Type: `static const s8`
  - Dimensions: `[RTW89_RU_NUM][RTW89_NTX_NUM][RTW89_REGD_NUM][RTW89_5G_CH_NUM]`
  - Same concept for 5 GHz channels; this chunk only shows its beginning.
- Regulatory-domain indices include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, `RTW89_UK`, `RTW89_MEXICO`, `RTW89_UKRAINE`, `RTW89_CHILE`, `RTW89_QATAR`, and `RTW89_THAILAND`.

Dependencies are compile-time constants/types from the surrounding driver: `s8`, `RTW89_RU_NUM`, `RTW89_NTX_NUM`, `RTW89_REGD_NUM`, `RTW89_2G_CH_NUM`, `RTW89_5G_CH_NUM`, and the `RTW89_*` regulatory-domain enum values. The tables rely on C designated initializers, so unspecified cells default to zero.

Integration role: these arrays are calibration/regulatory data, not executable logic. They are likely consumed by 8852C transmit-power selection code elsewhere in the same driver family, keyed by RU allocation, number of TX streams, regulatory domain, band, and channel index. This chunk itself shows no call sites.

Risks and review points:

- `127` appears very frequently and likely acts as a sentinel or disabled/unbounded value, but that meaning must be confirmed in the lookup/interpretation code.
- Negative `s8` values such as `-30`, `-20`, `-6`, `-4`, and `-2` are intentional-looking limits or sentinels; consumers must preserve signed interpretation.
- Sparse designated initialization means missing entries silently become `0`, which may be a valid-looking but unintended power limit.
- The last index appears to be an internal channel table index, not necessarily the IEEE channel number.
- Regulatory correctness is data-sensitive: changing one domain/channel/RU value can affect legal transmit behavior.

Study notes: read this file as generated or vendor-derived policy data. The useful structure is in the dimensions and index conventions, not individual repeated constants. For changes, compare patterns by RU group, NTX index, regulatory domain, and channel-index ranges rather than editing isolated values by hand.
