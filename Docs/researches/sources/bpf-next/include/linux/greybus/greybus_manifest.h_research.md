# Research: sources/bpf-next/include/linux/greybus/greybus_manifest.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus/greybus_manifest.h`
- Purpose: wire-format definitions for Greybus manifests and manifest descriptors.
- Important symbols/config: descriptor-type enum, protocol enum, class enum, interface feature bit `GREYBUS_INTERFACE_FEATURE_TIMESYNC`; packed descriptor structs for string/interface/bundle/cport; packed manifest header/container structs.
- Dependencies/integration: used by manifest parsing and by control-protocol manifest retrieval.
- Risks: all packed structs and enum values are wire ABI; little-endian fields (`__le16`) and non-NUL-terminated strings are explicitly defined and easy to misuse.
- Study notes: bundle descriptors define class-based driver matching, while CPort descriptors map bundle membership to protocol IDs.
