# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/gre_inner_v4_multipath.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/gre_inner_v4_multipath.sh`
Tests weighted multipath distribution for IPv4 traffic carried inside GRE/IPv4, with two VLAN-separated underlay paths and packet accounting via `tc` on SW3. The key configuration is `net.ipv4.fib_multipath_hash_policy 2` plus route weight changes on the underlay nexthops; this is a focused data-plane distribution test rather than a tunnel API test.
