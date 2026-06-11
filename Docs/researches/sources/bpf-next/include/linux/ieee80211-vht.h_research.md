# Research: sources/bpf-next/include/linux/ieee80211-vht.h

Source group: `group-003763-48fbf606ec7d`
Grouped report: `Docs/researches/groups/group-003763-48fbf606ec7d_research.md`

## `sources/bpf-next/include/linux/ieee80211-vht.h`
- Purpose: 802.11ac VHT definitions for capabilities, operation, MCS maps, opmode notification, and max-NSS calculation API.
- Important symbols/config: `struct ieee80211_vht_mcs_info`, `ieee80211_vht_cap`, `ieee80211_vht_operation`; VHT capability masks, channel-width enums, opmode bit enum, VHT MCS support enum, and exported `ieee80211_get_vht_max_nss()`.
- Dependencies: basic types/Ethernet sizes; consumers also need cfg80211/mac80211 logic for the exported max-NSS function implementation.
- Integration role: foundational header for VHT capability parsing and rate-control/channel-width decisions; `ieee80211_get_vht_max_nss()` is the notable cross-subsystem utility.
- Risks: VHT extended NSS bandwidth handling is subtle, which is why the max-NSS logic is centralized rather than inline. The packed structs are raw wire format and require explicit endian handling by callers.
- Study notes: focus on `supp_mcs` encoding and the `EXT_NSS_BW` related masks; later HE/EHT/UHR capabilities extend rather than replace many of these bandwidth/NSS concepts.
