# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/br_netfilter.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/br_netfilter.sh`
Purpose: regression test for `br_netfilter` combined with conntrack under bridge/multicast/macvlan traffic, with kernel taint as a failure signal. Important pieces are multi-namespace bridge setup, nftables rules to enable conntrack and drop broadcast in bridge forward, and repeated broadcast `ping -b` via `bcast_ping()`. Dependencies: `lib.sh`, `nft`, `modprobe br_netfilter`, ping, namespaces. Risks/study notes: success criterion is largely “no crash/taint plus connectivity”; broadcast stress is timing/race sensitive.
