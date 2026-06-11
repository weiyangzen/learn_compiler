# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_bridge.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_bridge.h`
Purpose: bridge-specific conntrack hook registration contract. Important symbols are `struct nf_ct_bridge_info` and register/unregister APIs. Dependencies are module/types/Ethernet and `nf_hook_ops`; integration role is letting bridge-aware conntrack code publish a set of hook ops as a unit. Study note: no SPDX line here beyond plain guard style; otherwise very small surface.
