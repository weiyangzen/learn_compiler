# Research: sources/bpf-next/net/mac80211/aes_cmac.h

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/aes_cmac.h`
- Purpose: declaration header for the CMAC MIC helper.
- Important symbols: `ieee80211_aes_cmac(...)` with explicit key type `struct aes_cmac_key`.
- Dependencies: `crypto/aes-cbc-macs.h`.
- Integration role: lets integrity-protection code call the CMAC implementation without re-exposing its internals.
- Risks/study notes: no constants here beyond the key type; actual framing rules live only in the `.c`.
