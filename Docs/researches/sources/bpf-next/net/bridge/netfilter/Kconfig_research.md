# Research: sources/bpf-next/net/bridge/netfilter/Kconfig

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/Kconfig`
Purpose: declares build-time bridge netfilter feature switches for nftables bridge expressions, bridge conntrack, and legacy ebtables tables/matches/targets/watchers.

Important symbols/configuration: top-level toggles are `NF_TABLES_BRIDGE`, `NF_CONNTRACK_BRIDGE`, `BRIDGE_NF_EBTABLES_LEGACY`, and `BRIDGE_NF_EBTABLES`; individual modules are exposed as `BRIDGE_EBT_*`, `NFT_BRIDGE_META`, and `NFT_BRIDGE_REJECT`.

Dependencies and integration: establishes whether source files in `net/bridge/netfilter/` are built and which bridge/netfilter families they bind to; several options depend on IPv4/IPv6 reject support, `NETFILTER_XTABLES`, `NFT_REJECT`, or `IPV6`.

Risks: configuration combinations alter available ABI/user features substantially; legacy ebtables and nftables bridge support coexist, so deployments can compile overlapping but different control planes.

Study notes: read this as the feature map for the whole directory. `NF_CONNTRACK_BRIDGE` is explicitly positioned as a replacement for old `br_netfilter`-style native bridge tracking.
