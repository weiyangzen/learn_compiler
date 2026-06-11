# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/sar.h

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/sar.h`
- Purpose: small SAR API header.
- Important symbols: `RTW_COMMON_SAR_FCT` documents cfg80211 SAR unit scaling, `struct rtw_sar_arg`, `rtw_sar_capa`, and function prototypes.
- Dependencies: `main.h` for core types and cfg80211 declarations.
- Integration role: shared interface between regulatory/cfg80211 paths and transmit-power code.
- Risks/study notes: header is intentionally minimal; the factor comment is important because all SAR conversions depend on it.
