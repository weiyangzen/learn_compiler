# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/gre_custom_multipath_hash.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/gre_custom_multipath_hash.sh`
Overlay-aware custom hash test for GRE over IPv4 underlay, using inner L3/L4 fields to drive underlay ECMP path choice and measuring distribution via VLAN-specific `tc` counters on SW3. It mirrors the plain `custom_multipath_hash.sh` structure but with tunnel setup and inner-field masks (`0x0040`..`0x0800`); visible asymmetry to study is that the IPv6-overlay subtests still program `net.ipv4.fib_multipath_hash_fields`, which may be intentional for IPv4 underlay or may warrant verification.
