# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_inner_v6_multipath.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_inner_v6_multipath.sh`
Purpose: IPv6-inner counterpart to the previous test, checking that IPv6-over-IPv6 GRE load balances across multiple underlay next hops; key symbols are `multipath6_test()`, `sysctl_set net.ipv6.fib_multipath_hash_policy 2`, VLAN split paths, and `tc` rule deltas on `$ul32`; it integrates with `lib.sh` exactly like the IPv4-inner variant; risk/study note: behavior hinges on inner-flow entropy generation from mausezahn address ranges, so failures would point at hashing/policy handling more than pure connectivity.
