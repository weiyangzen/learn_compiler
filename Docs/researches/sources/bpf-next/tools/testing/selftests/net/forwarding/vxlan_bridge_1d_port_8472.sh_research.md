# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1d_port_8472.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1d_port_8472.sh`
Purpose: Thin wrapper that reruns a minimal 802.1d IPv4 VXLAN test with UDP port `8472` instead of the default `4789`.

Important symbols/configuration: Overrides `VXPORT=8472`, narrows `ALL_TESTS` to `ping_ipv4`, then sources `vxlan_bridge_1d.sh`.

Dependencies: Entire behavior is inherited from `vxlan_bridge_1d.sh`.

Integration role: Regression coverage for non-default VXLAN destination port handling.

Risks: Only the basic ping path is exercised; flood, unicast, ECN, and learning behavior are not revalidated on port 8472.

Study notes: Because it sources the main script, variable override order is the whole mechanism.
