## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822b_table.c`

This chunk is a large static data section for the Realtek `rtw88` RTL8822B wireless driver. It contains RF radio programming tables and transmit power limit tables rather than executable logic. The data is encoded as `u32` register/value sequences with conditional selector words such as `0x83000000`, `0x930000xx`, `0x900000xx`, `0xA0000000`, and `0xB0000000`, plus RF register writes like `0x03E`, `0x03F`, `0x0EF`, `0x030`, `0x061`-`0x063`, etc.

Important visible symbols:
- `rtw8822b_rf_a[]`: the end of RF path A table is visible, followed by `RTW_DECL_TABLE_RF_RADIO(rtw8822b_rf_a, A)`.
- `rtw8822b_rf_b[]`: full/large RF path B radio table begins here and is registered via `RTW_DECL_TABLE_RF_RADIO(rtw8822b_rf_b, B)`.
- `rtw8822b_txpwr_lmt_type0[]`, `rtw8822b_txpwr_lmt_type2[]`, `rtw8822b_txpwr_lmt_type5[]`: arrays of `struct rtw_txpwr_lmt_cfg_pair`, each registered with `RTW_DECL_TABLE_TXPWR_LMT(...)`.

The RF tables depend on the surrounding `rtw88` table interpreter and macro definitions, which are not visible in the chunk. The repeated condition blocks likely select different register values by channel group, band, RF path, package, regulatory domain, or hardware cut, but the precise meaning of each selector word cannot be confirmed from this chunk alone. The `0xFFE` entries likely represent delay/no-op markers in the table format, but that also depends on unavailable parser code.

The transmit power limit tables are structured six-field tuples. The visible pattern strongly suggests dimensions such as band/type/bandwidth/rate-section/channel/power-limit, but field names are not visible here, so notes should treat them as opaque `rtw_txpwr_lmt_cfg_pair` initializers. Values of `63` appear frequently and likely serve as a sentinel or maximum/unlimited value, but this must be confirmed from the struct consumer.

Integration role: these tables are firmware/hardware bring-up configuration consumed by the RTL8822B driver during RF initialization and power-limit setup. The `RTW_DECL_TABLE_*` macros probably expose table metadata, length, and typed descriptors to common `rtw88` initialization code.

Risks:
- Data-only tables are brittle: a single changed hex literal can alter RF calibration, channel behavior, regulatory transmit power, or device stability.
- The table encoding is not self-documenting; safe edits require the matching table parser, chip docs, or vendor-generated source.
- Power limit arrays are regulatory-sensitive. Incorrect limits can cause noncompliant transmit power.
- Since this is a partial chunk, array starts/headers/includes and macro definitions are unavailable, so ABI/layout assumptions should not be made beyond visible declarations.

Study notes:
- Read the definitions of `RTW_DECL_TABLE_RF_RADIO`, `RTW_DECL_TABLE_TXPWR_LMT`, and `struct rtw_txpwr_lmt_cfg_pair` before modifying anything.
- Trace the RF table interpreter to understand selector words and delay markers.
- Compare RF A and RF B tables when debugging path-specific radio behavior.
- For power-limit work, verify how `type0`, `type2`, and `type5` are selected at runtime and what each tuple field represents.
