# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_custom_multipath_hash.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_custom_multipath_hash.sh`
IPv6-underlay version of the overlay custom-hash GRE test, building `ip6gre` tunnels across an IPv6 ECMP fabric and checking that inner IPv4/IPv6 fields determine path spread. It depends on `net.ipv6.fib_multipath_hash_policy` / `fib_multipath_hash_fields`, VRFs, `tc`, and Mausezahn; use it to compare inner-field hashing behavior between IPv4 and IPv6 underlays.
