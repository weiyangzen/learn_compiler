# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_flowtable.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_flowtable.sh`
Purpose: end-to-end flowtable offload regression suite with PMTU variation, NAT, DSCP mangling, IPIP/IP6 tunnels, bridge/VLAN topologies, and IPsec tunnel mode. Important mechanisms are nft `flowtable f1`, forward-chain counters `routed_orig/routed_repl`, real TCP file transfers via `socat`, and validation helpers `check_counters`, `check_dscp`, and `check_transfer`. Dependencies: `nft`, `socat`, xfrm/IPsec, IPIP/IP6 tunnels, VLAN/bridge support, namespaces, sysctls. Risks/study notes: extremely integration-heavy and timing/state sensitive; it mutates routing, MTUs, nft rules, and xfrm state repeatedly, so failures may be environmental as much as functional.
