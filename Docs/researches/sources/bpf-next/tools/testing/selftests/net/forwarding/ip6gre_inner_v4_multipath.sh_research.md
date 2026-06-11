# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_inner_v4_multipath.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_inner_v4_multipath.sh`
Purpose: builds a 4-switch, 2-host IPv6 underlay with an IPv4-over-GRE overlay to verify ECMP and weighted multipath hashing on inner headers; important symbols/config are `fib_multipath_hash_policy=2`, VLAN-based dual paths (`111`/`222`), `tc` counters on `$ul32`, and `multipath4_test()` using mausezahn source/destination ranges; it depends heavily on `lib.sh` helpers for VRFs, interfaces, counters, sysctls, and `multipath_eval`; study notes: `sw3_destroy()` uses `2001:Db8...` case variants (syntactically fine) and the test intentionally mutates route weights then restores them.
