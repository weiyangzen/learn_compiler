# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_zones_common.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_zones_common.h`
- Purpose: common zone identifier structure and flags for conntrack zoning.
- Key symbols: `NF_CT_DEFAULT_ZONE_ID`, direction masks, `NF_CT_FLAG_MARK`, `nf_conntrack_zone`, `nf_ct_zone_dflt`.
- Dependencies/integration: reused by conntrack tuple/common code and zone-aware rule paths.
- Risks/study notes: `dir` is a bitmask over original/reply directions, not an enum value; `flags` currently only exposes mark semantics here.
