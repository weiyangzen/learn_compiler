# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/util.c

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/util.c`
- Purpose: numeric helpers for dB/linear-power conversion plus a small buffer-truncation utility.
- Important symbols: `db_invert_table[]`, `rtw89_linear_to_db_quarter()`, `rtw89_linear_to_db()`, `rtw89_db_quarter_to_linear()`, `rtw89_db_to_linear()`, `rtw89_might_trailing_ellipsis()`.
- Implementation details: conversions use a precomputed lookup table indexed in quarter-dBm units over a bounded range and binary search with nearest-neighbor rounding.
- Dependencies: exported functions are used by SAR/TAS and likely other RF/power code; only local header dependency is `util.h`.
- Integration role: centralizes dB math without floating point, which is important in kernel code and for TAS’s rolling power calculations.
- Risks: table bounds define the supported range; callers outside `[-41.25, 96] dBm` are clamped on the reverse conversion path.
- Study notes: `rtw89_might_trailing_ellipsis()` only overwrites the tail when the caller has fully or nearly fully consumed the buffer, so it is meant as a post-formatting hint rather than safe string building.
