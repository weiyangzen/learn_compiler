# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1d_port_8472_ipv6.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1d_port_8472_ipv6.sh`
Purpose: IPv6/dual-stack wrapper for 802.1d VXLAN using UDP port `8472`.

Important symbols/configuration: Sets `VXPORT=8472`, keeps only `ping_ipv4` and `ping_ipv6`, then sources `vxlan_bridge_1d_ipv6.sh`.

Dependencies: Inherited from `vxlan_bridge_1d_ipv6.sh`.

Integration role: Ensures non-default VXLAN UDP port works for both IPv4 and IPv6 payload reachability under IPv6 transport.

Risks: Narrow coverage; only basic reachability is retested.

Study notes: This is a parameterized smoke test, not an independent topology definition.
