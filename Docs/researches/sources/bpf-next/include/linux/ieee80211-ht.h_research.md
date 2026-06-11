# Research: sources/bpf-next/include/linux/ieee80211-ht.h

Source group: `group-003763-48fbf606ec7d`
Grouped report: `Docs/researches/groups/group-003763-48fbf606ec7d_research.md`

## `sources/bpf-next/include/linux/ieee80211-ht.h`
- Purpose: 802.11n HT definitions for capabilities, operation, BAR/block-ack, MCS sets, and associated masks/enums.
- Important symbols/config: `struct ieee80211_bar`, `ieee80211_mcs_info`, `ieee80211_ht_cap`, `ieee80211_ht_operation`; HT capability and operation masks, A-MPDU sizing/density enums, SMPS values, and action-code enums.
- Dependencies: `types.h`, `if_ether.h`; many later HE/VHT headers conceptually build on HT enums/macros such as MPDU spacing and max AMPDU factors.
- Integration role: foundational ABI/header for mac80211 and cfg80211 HT IE parsing, BA negotiation, and capability advertisement.
- Risks: bitfields encode multiple spec domains in compact masks; users must apply shift/mask pairs correctly. No validation helpers are provided here, so size and endian handling are caller responsibilities.
- Study notes: this file is mostly fixed-layout spec transcription; useful anchor points are MCS encoding (`IEEE80211_HT_MCS_*`) and BA/AMPDU constants that later generations extend.
