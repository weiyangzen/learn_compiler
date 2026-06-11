## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8852c_table.c`

This chunk is mostly regulatory transmit-power limit data for the Realtek RTW89 8852C wireless driver. It ends one large prior table of regional/channel limits, then defines `static const s8 rtw89_8852c_txpwr_lmt_6g[...]`, a 7-dimensional 6 GHz transmit power limit table.

Important visible symbol:

```c
static const s8 rtw89_8852c_txpwr_lmt_6g
	[RTW89_6G_BW_NUM][RTW89_NTX_NUM][RTW89_RS_LMT_NUM]
	[RTW89_BF_NUM][RTW89_REGD_NUM]
	[NUM_OF_RTW89_REG_6GHZ_POWER][RTW89_6G_CH_NUM]
```

The table is populated with C designated initializers keyed by bandwidth index, TX chain count, rate-section limit index, beamforming flag, regulatory domain, 6 GHz power type index, and channel index. Visible regulatory-domain selectors include `RTW89_WW`, `RTW89_FCC`, `RTW89_ETSI`, `RTW89_MKK`, `RTW89_IC`, `RTW89_KCC`, `RTW89_ACMA`, `RTW89_CN`, `RTW89_UK`, `RTW89_MEXICO`, `RTW89_UKRAINE`, `RTW89_CHILE`, `RTW89_QATAR`, and `RTW89_THAILAND`.

The values are signed 8-bit limits. Positive values dominate, but negative entries such as `-2` and `-4` appear in some 6 GHz rows, so the `s8` type is semantically important. The repeated `127` values appear to act as a sentinel or special limit marker for unavailable, blocked, or otherwise exceptional regulatory/channel combinations, but this chunk does not show the consumer that defines the exact meaning.

Dependencies are almost entirely macro and enum definitions from elsewhere in the RTW89 driver: dimension constants like `RTW89_6G_BW_NUM`, regulatory-domain indexes like `RTW89_FCC`, Linux integer type `s8`, and `NUM_OF_RTW89_REG_6GHZ_POWER`. This table has no executable logic in the visible chunk, but it is ABI/binary-relevant in the sense that it contributes large static read-only data to the driver object and must match the consuming lookup code’s expected dimension ordering exactly.

Integration role: the table likely feeds the RTW89 8852C transmit-power calculation path, constraining output power by band/channel, bandwidth, stream count, rate section, beamforming state, regulatory domain, and 6 GHz power class. The preceding visible table covers similar per-domain/channel data outside the newly declared 6 GHz table.

Risks and study notes: this is high-risk regulatory data because copy/paste or index mistakes can silently change allowed transmit power. The sparse designated initializer style helps avoid positional ambiguity, but the numeric indices are still opaque without the enum definitions. The main things to verify when studying adjacent chunks are the table name preceding this chunk, the lookup functions that consume `rtw89_8852c_txpwr_lmt_6g`, the exact meaning of `127`, and whether channel indexes map directly to 6 GHz channel numbers or to driver-local channel groups.
