# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/sar.h

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/sar.h`
- Purpose: public SAR/TAS interface for the driver.
- Important symbols: `struct rtw89_sar_parm` carries frequency, TX-chain count, and optional forced RF path; `struct rtw89_sar_handler` defines a SAR source backend.
- Exposed API: query/print helpers, cfg80211 SAR setter, TAS reset/scan/channel-context hooks, firmware timer control, init/track entry points, plus exported `rtw89_sar_capa`.
- Dependencies: `core.h` types, cfg80211 SAR structs, and the source-specific implementations in `sar.c`.
- Integration role: this is the contract used by other `rtw89` modules to obtain tx-power limits and notify SAR/TAS lifecycle changes.
- Study notes: `RTW89_SAR_TXPWR_MAC_MAX/MIN` define the clamped MAC-facing range; actual source units may differ and are normalized by the handler callbacks.
