# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/q_in_vni_ipv6.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/q_in_vni_ipv6.sh`
Purpose: IPv6 version of the Q-in-VNI topology, using IPv6 underlay and overlay addressing but the same 802.1ad + VxLAN + namespace structure; important symbols mirror the IPv4 file, with `udp6zerocsum{rx,tx}` options on `vx100` and `ping_ipv6()` as the active test; it depends on `lib.sh` in the same way, especially `in_ns` and interface/VRF helpers; study note: this is effectively the IPv6 topology twin, useful for comparing underlay-specific assumptions such as FDB destinations and route programming.
