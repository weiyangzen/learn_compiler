# Research: sources/bpf-next/include/linux/ieee80211-nan.h

Source group: `group-003763-48fbf606ec7d`
Grouped report: `Docs/researches/groups/group-003763-48fbf606ec7d_research.md`

## `sources/bpf-next/include/linux/ieee80211-nan.h`
- Purpose: Wi-Fi Aware/NAN attribute definitions and attribute-iteration helper.
- Important symbols/config: NAN operation/device-capability bitmasks, attribute IDs, `struct ieee80211_nan_attr`, master-indication and anchor-master-info structs, and `for_each_nan_attr`.
- Dependencies: implicit use of endian helpers and `ETH_ALEN`; otherwise very lightweight.
- Integration role: higher-level NAN parsing code can walk packed NAN attributes safely-ish using the provided macro and interpret selected standard attributes.
- Risks: `for_each_nan_attr` only enforces structural bounds based on each attribute length; callers still need semantic validation for specific attribute payloads.
- Study notes: this header is intentionally small; the packed union in `ieee80211_nan_anchor_master_info` exposes both raw rank and decomposed fields, which is useful when comparing wire representation vs. local comparisons.
