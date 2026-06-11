# Research: sources/bpf-next/net/mac80211/parse.c

Source group: `group-004093-6bba90a23d0b`
Grouped report: `Docs/researches/groups/group-004093-6bba90a23d0b_research.md`

## `sources/bpf-next/net/mac80211/parse.c`
- Purpose: parses 802.11 information elements into a rich `ieee802_11_elems` structure, including extension IEs, MBSSID profiles, and EHT multi-link defragmentation.
- Important symbols:
  - `struct ieee80211_elems_parse` wraps the public parse result and scratch storage used for defragmentation/merged profiles.
  - `_ieee802_11_parse_elems_full()` is the core parser. It iterates elements, records pointers/lengths, validates sizes and frame-type legality, tracks duplicate singleton IEs, and accumulates CRC over filtered elements.
  - `ieee80211_parse_extension_element()` handles `WLAN_EID_EXTENSION` subtypes for HE/EHT/UHR, including ML discovery of basic/reconfiguration/EPCS elements.
  - `ieee802_11_parse_elems_full()` allocates the scratch-backed parse object, optionally merges non-transmitted BSS profiles or parses link-specific MLE station profiles, then reparses inherited/inner elements.
  - MLE helpers: `ieee80211_prep_mle_link_parse()`, `ieee80211_mle_get_sta_prof()`, `ieee80211_mle_defrag_reconf()`, `ieee80211_mle_defrag_epcs()`.
- Dependencies/configuration:
  - Depends heavily on cfg80211 helpers such as `cfg80211_find_elem()`, `cfg80211_find_ext_elem()`, `cfg80211_defragment_element()`, `cfg80211_merge_profile()`, `cfg80211_is_element_inherited()`.
  - Behavior gated by `params->mode` (`HT/VHT/HE/EHT/UHR/S1G`) and frame `type`.
  - Exports `ieee802_11_parse_elems_full()` for KUnit visibility.
- Integration role: shared IE decoder for beacon/probe/assoc/action processing throughout mac80211; it converts raw element streams into typed views without copying unless needed for merged/defragmented content.
- Risks:
  - Scratch sizing is `3 * params->len`; correctness depends on that being sufficient for defragmented/merged representations.
  - Duplicate-element handling is selective; only certain element IDs are treated as singleton. Extending parser behavior requires care not to misclassify valid repeats.
  - Multi-link parsing is subtle: outer parse collects ML references, inner parse overlays per-link or nontransmitted profile data, and vendor IE skipping changes between passes.
- Study notes:
  - Read in this order: core loop, extension-element switch, MBSSID helper, MLE prep/defrag, public wrapper.
  - The output is mostly pointer-based into caller memory, except scratch-backed merged/defragmented artifacts.
