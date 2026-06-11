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
