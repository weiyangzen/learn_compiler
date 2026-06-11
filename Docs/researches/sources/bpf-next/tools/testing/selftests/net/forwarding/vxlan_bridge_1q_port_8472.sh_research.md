# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_port_8472.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_port_8472.sh`
Purpose: Wrapper that reruns the minimal 1q IPv4 VXLAN test on UDP port `8472`.

Important symbols/configuration: Sets `VXPORT=8472`, reduces `ALL_TESTS` to `ping_ipv4`, then sources `vxlan_bridge_1q.sh`.

Dependencies: Inherited from `vxlan_bridge_1q.sh`.

Integration role: Smoke coverage for alternative VXLAN UDP port under VLAN-aware IPv4 bridging.

Risks: Only basic reachability is checked.

Study notes: Same override pattern as the 1d port wrapper.
