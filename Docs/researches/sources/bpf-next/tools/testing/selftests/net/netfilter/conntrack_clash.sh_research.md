# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_clash.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_clash.sh`
Purpose: exercises conntrack clash resolution both with DNAT load balancing and without NAT by sending UDP collision traffic. Important pieces are nft DNAT rules in `nsrouter`, `spawn_servers()` with `socat`, `run_one_clash_test()` invoking `./udpclash`, and detection via `conntrack -S` `clash_resolve` counters. Dependencies: `nft`, `conntrack`, `socat`, `udpclash`, `lib.sh`. Risks/study notes: intentionally probabilistic; repeated attempts can yield `XFAIL` if timing never triggers parallel insertion.
