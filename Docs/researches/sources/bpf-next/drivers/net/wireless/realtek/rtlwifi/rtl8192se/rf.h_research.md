# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/rf.h

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/rf.h`
Purpose: small public header for RTL8192SE RF functions.

Important symbols/configuration:
- `RF6052_MAX_TX_PWR` defines the per-byte TX power clamp used in `rf.c`.
- Declares bandwidth, RF config, CCK power, and OFDM power entry points.

Dependencies: needs `struct ieee80211_hw` and `u8` from included kernel/rtlwifi headers via includers.

Integration role: interface boundary between PHY/HW orchestration code and this chip’s RF6052 implementation.

Risks:
- Minimal validation surface; all semantic constraints are implicit in callers.
- Header exposes only max TX power constant, so most RF programming behavior remains non-self-describing.

Study notes: use as the index to find radio bring-up and TX power paths; all implementations are in `rf.c`.
