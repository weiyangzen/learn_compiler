# Research: sources/bpf-next/net/mac80211/wpa.h

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac80211/wpa.h`
- Purpose: header for the WPA/TKIP/CCMP/GCMP/BIP handler entry points used by mac80211.
- Important symbols: declarations for Michael MIC hooks, TKIP/CCMP/GCMP encrypt/decrypt handlers, and AES-CMAC/AES-GMAC management protection handlers.
- Dependencies: `ieee80211_i.h`, skb/types.
- Integration role: defines the cryptographic handler surface consumed by TX/RX processing stages elsewhere in mac80211.
- Risks: the header exposes only high-level handler APIs; correct mic length selection for CCMP/CMAC variants is a caller responsibility.
- Study notes: helpful for mapping which cipher families have dedicated per-packet handlers versus shared helper internals hidden in `wpa.c`.
