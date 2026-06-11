# Research: sources/bpf-next/include/net/netfilter/br_netfilter.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/br_netfilter.h`
Purpose: bridge/netfilter glue for skb bridge metadata, encapsulation handling, and IPv6 bridge prerouting. Important symbols are `nf_bridge_alloc()`, `nf_bridge_update_protocol()`, hook/protocol helpers, encapsulation push helper, `bridge_parent_rtable()`, and config-gated IPv6 validation/prerouting helpers. Dependencies include netfilter, bridge private internals, skb extensions, and optional IPv6 support; integration role is the bridge-specific adapter layer for netfilter processing. Risks/study notes: it includes a bridge private header via relative path, indicating tight coupling; many helpers compile to stubs or `NULL` when bridge netfilter/IPv6 support is absent.
