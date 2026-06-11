# Research: sources/bpf-next/include/linux/ieee80211-eht.h

Source group: `group-003763-48fbf606ec7d`
Grouped report: `Docs/researches/groups/group-003763-48fbf606ec7d_research.md`

## `sources/bpf-next/include/linux/ieee80211-eht.h`
- Purpose: 802.11be EHT definitions and size/parsing helpers for capability, operation, multi-link, TTLM, and related action elements.
- Important symbols/config: packed element structs (`ieee80211_eht_cap_elem*`, `ieee80211_eht_operation*`, `ieee80211_multi_link_elem`, `ieee80211_mle_per_sta_profile`), large capability bitmask sets, protected action enums, and inline validators/parsers such as `ieee80211_eht_capa_size_ok()`, `ieee80211_mle_size_ok()`, `ieee80211_tid_to_link_map_size_ok()`, and EML timing conversion helpers.
- Dependencies: depends directly on HE definitions (`linux/ieee80211-he.h`), generic bit helpers like `u16_get_bits()`, unaligned access helpers, Ethernet address sizes, and element-iteration infrastructure like `for_each_element`.
- Integration role: mac80211/cfg80211 parsing code uses this header to validate variable-length EHT/MLD IEs before field extraction; helpers encode spec layout rules so drivers/parsers avoid duplicating offset math.
- Risks: many accessors assume prior validation and correct element type; using them without `*_size_ok()` / `*_type_ok()` is unsafe. Offset math is presence-bit driven and easy to desynchronize if spec revisions change layouts.
- Study notes: the file is split between raw spec constants and defensive parsers. Follow `ieee80211_eht_mcs_nss_size()`, PPE-size logic, and multi-link common-field walking to understand how variable IE lengths are derived.
