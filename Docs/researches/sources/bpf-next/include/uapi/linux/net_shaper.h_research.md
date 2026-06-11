# Research: sources/bpf-next/include/uapi/linux/net_shaper.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/net_shaper.h`
- Purpose: Auto-generated netlink schema for configuring generic network shapers and querying capabilities.
- Important symbols/deps: Family name/version; enums for shaper scope, metric, attrs for handles and capabilities, and commands `GET`, `SET`, `DELETE`, `GROUP`, `CAP_GET`.
- Integration/risk/study notes: This is schema-first UAPI with nested handle attrs (`scope`, `id`); `NET_SHAPER_SCOPE_NODE` hints at hierarchical scheduling trees, so parent/leaf semantics are important despite the lack of structs.
