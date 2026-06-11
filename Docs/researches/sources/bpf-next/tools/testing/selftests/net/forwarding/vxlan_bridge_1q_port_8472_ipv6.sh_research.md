# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_port_8472_ipv6.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_port_8472_ipv6.sh`
Purpose: Wrapper for VLAN-aware IPv6-underlay VXLAN tests on UDP port `8472`.

Important symbols/configuration: Sets `VXPORT=8472`, restricts tests to `ping_ipv4` and `ping_ipv6`, then sources `vxlan_bridge_1q_ipv6.sh`.

Dependencies: Inherited from `vxlan_bridge_1q_ipv6.sh`.

Integration role: Confirms alternate port support for dual-stack 1q VXLAN reachability.

Risks: Narrow coverage versus the full base script.

Study notes: Useful mainly as a compatibility check for legacy VXLAN port selection.
