# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822b_table.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822b_table.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822b_table.c/chunk-6342fddd307e-00001-of-00002_research.md` |
| 2 | 262144-495429 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822b_table.c/chunk-6342fddd307e-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6342fddd307e-00001-of-00002`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8822b_table.c`

Partial view of a Realtek `rtw88` RTL8822B hardware table source file. It is almost entirely static initialization data used to program chip MAC, AGC, baseband, power-gain, and RF registers during PHY/device setup.

**Purpose:** provides register/value tables for RTL8822B configuration. The arrays are not algorithmic code; they encode hardware bring-up sequences consumed by shared rtw88 PHY table loaders.

**Important symbols and configuration:**
- `rtw8822b_mac[]`: MAC register/value pairs, declared with `RTW_DECL_TABLE_PHY_COND(rtw8822b_mac, rtw_phy_cfg_mac)`.
- `rtw8822b_agc[]`: very large AGC table, mostly writes to `0x81C`, with condition marker words such as `0x80000000`, `0x90000001`, `0xA0000000`, `0xB0000000`.
- `rtw8822b_bb[]`: baseband register initialization table, including direct register writes across ranges like `0x800`-`0x1CFC`, repeated path-specific writes to `0xC*` and `0xE*`, and many indirect/programmed writes through `0x1B80`.
- `rtw8822b_bb_pg_type2[]`, `rtw8822b_bb_pg_type3[]`, `rtw8822b_bb_pg_type5[]`: arrays of `struct rtw_phy_pg_cfg_pair` for per-type BB power gain settings; declared with `RTW_DECL_TABLE_BB_PG(...)`.
- `rtw8822b_rf_a[]`: RF path A register table begins near the end of the chunk and is truncated mid-entry.

**Dependencies:** includes `main.h`, `phy.h`, and `rtw8822b_table.h`. Visible dependencies include `u32`, `struct rtw_phy_pg_cfg_pair`, `RTW_DECL_TABLE_PHY_COND`, `RTW_DECL_TABLE_BB_PG`, and loader symbols such as `rtw_phy_cfg_mac`, `rtw_phy_cfg_agc`, and `rtw_phy_cfg_bb`.

**Integration role:** these declarations likely expose typed table descriptors for the RTL8822B driver to consume during initialization. The `*_COND` macro names indicate that the table interpreter supports conditional sections, visible through sentinel-like high-bit constants interleaved with normal register/value pairs.

**Risks:** the data is highly order-sensitive and almost entirely magic constants. A single changed value, deleted duplicate, or misplaced conditional marker can alter hardware programming. The repeated writes to the same register addresses appear intentional. The chunk ends before `rtw8822b_rf_a[]` completes, so RF table declarations and any later tables cannot be assessed here.

**Study notes:** read this file as generated/vendor hardware programming data rather than conventional C logic. Focus on table structure, macro expansion, and how `phy.h` interprets conditional markers before changing values. For review, compare against known-good vendor tables or adjacent chip table files rather than reasoning from constants alone.

### Chunk 2: `chunk-6342fddd307e-00002-of-00002`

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
