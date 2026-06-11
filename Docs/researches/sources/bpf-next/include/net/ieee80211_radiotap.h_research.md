# Research: sources/bpf-next/include/net/ieee80211_radiotap.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/ieee80211_radiotap.h`
- Purpose: comprehensive radiotap header, field, and TLV definitions for 802.11 monitor metadata.
- Important symbols: `struct ieee80211_radiotap_header`, large enums for presence bits and per-field flags, typed payload structs for VHT/HE/EHT/TLV/vendor formats, and `ieee80211_get_radiotap_len()`.
- Dependencies/integration: relies on packed layout, unaligned little-endian access, and `__struct_group`; this is effectively a protocol ABI header.
- Risks/study notes: extremely layout-sensitive; new presence bits and TLV payloads make parsing versionless and bitmap-driven, so consumers must honor alignment/length rules rather than assume fixed order.
