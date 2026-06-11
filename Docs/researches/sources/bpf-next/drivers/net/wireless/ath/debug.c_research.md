# Research: sources/bpf-next/drivers/net/wireless/ath/debug.c

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/debug.c`
- Purpose: Small shared utility to stringify `nl80211_iftype`.
- Important symbols: `ath_opmode_to_string()`.
- Dependencies/config: `ath.h`, exported with `EXPORT_SYMBOL`.
- Integration role: Reusable logging helper for ATH-family drivers.
- Risks: No complex logic; unknown interface types collapse to `"UNKNOWN"`.
- Study notes: Covers modern P2P/OCB modes in addition to classic STA/AP/IBSS.
