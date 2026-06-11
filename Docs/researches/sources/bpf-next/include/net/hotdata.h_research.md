# Research: sources/bpf-next/include/net/hotdata.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/hotdata.h`
- Purpose: “read mostly” global networking fast-path data grouped into a single hot structure.
- Important symbols: `struct net_hotdata` aggregates common packet offload/protocol objects, skb caches, RPS knobs, per-CPU defer nodes, and frequently read sysctl-like tuning values.
- Dependencies/integration: conditionally embeds IPv4/IPv6 protocol/offload objects and RPS data; several legacy secret macros alias into this singleton.
- Risks/study notes: field order and cacheline intent matter for performance; exposing mutable tuning and protocol objects from one global increases coupling across fast paths.
