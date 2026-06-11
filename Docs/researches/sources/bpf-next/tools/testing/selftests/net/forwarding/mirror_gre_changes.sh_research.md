# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_changes.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_changes.sh`
Purpose: mutation test for mirror-to-GRE state changes, covering TTL updates, tunnel/device down-up, wrong remote address, tunnel deletion/recreation, and underlay route removal; important symbols are `test_span_gre_{ttl,tun_up,egress_up,remote_ip,tun_del,route_del}` and direct `ip link set dev $tundev type ...` reconfiguration; it depends on the standard mirror GRE topology and helpers; study notes: tunnel recreation explicitly requires mirror reinstall because the tc mirror target does not auto-rebind to a deleted/recreated netdevice.
