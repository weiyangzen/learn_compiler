# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_lib.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/ip6gre_lib.sh`
Purpose: shared IPv6 GRE topology library for flat and hierarchical models, providing host creation, switch/tunnel setup, traffic probes, MTU changes, and tunnel remote-address rewrites; important symbols are `sw*_flat_create/destroy`, `sw*_hierarchical_create/destroy`, `test_traffic_ip{4,6}ip6`, `test_mtu_change`, and `flat_/hier_remote_{change,restore}`; it depends on `lib.sh` and `tc_common.sh`, and is the core integration layer for all `ip6gre_*` wrappers; visible risk: `sw2_flat_destroy()` and `sw2_hierarchical_destroy()` delete `2001:db8:2::/64`, but setup added `2001:db8:1::/64`, so cleanup appears inconsistent.
