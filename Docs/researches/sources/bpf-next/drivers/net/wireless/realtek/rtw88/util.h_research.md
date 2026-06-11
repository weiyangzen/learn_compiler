# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/util.h

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/util.h`
- Purpose: lightweight utility header exposing iteration macros/functions and BSSID extraction helper.
- Important symbols: atomic iteration macros delegating to mac80211, function prototypes for mutex-protected iteration, and inline `get_hdr_bssid()`.
- Dependencies: mac80211 APIs and 802.11 header helpers.
- Integration role: common convenience layer used throughout RX/WOW and management paths.
- Risks/study notes: `get_hdr_bssid()` only handles ToDS/FromDS selection at the standard three-address level; it does not special-case four-address frames beyond that simple logic.
