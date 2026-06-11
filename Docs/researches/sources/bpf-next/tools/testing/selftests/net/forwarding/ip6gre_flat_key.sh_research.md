# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_flat_key.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_flat_key.sh`
Purpose: wrapper selftest for keyed IPv6 GRE in the shared “flat” topology; key symbols/config are `ALL_TESTS`, `NUM_NETIFS=6`, `setup_prepare()`, and `sw{1,2}_flat_create ... key 233`; it depends on `lib.sh` for harness/VRF/forwarding and `ip6gre_lib.sh` for topology, traffic, MTU, and remote-change helpers; integration role is a thin scenario selector, with risk mostly in cleanup/setup symmetry inherited from the library.
