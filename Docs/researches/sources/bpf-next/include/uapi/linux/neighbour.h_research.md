# Research: sources/bpf-next/include/uapi/linux/neighbour.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/neighbour.h`
- Purpose: UAPI for neighbor/ARP/FDB netlink messages, neighbor table configuration, cache info, and FDB extended attributes.
- Important symbols/deps: Core structs are `ndmsg`, `nda_cacheinfo`, `ndt_stats`, `ndtmsg`, `ndt_config`; attrs span `NDA_*`, `NDTA_*`, `NDTPA_*`, `NFEA_*`; flags/states include `NTF_*`, `NUD_*`.
- Integration/risk/study notes: This header mixes per-entry neighbor messages with table-configuration messages; many flags have nuanced lifetime semantics documented in comments, especially for bridge FDB entries and managed/external entries; study message family/context before interpreting an attr set.
