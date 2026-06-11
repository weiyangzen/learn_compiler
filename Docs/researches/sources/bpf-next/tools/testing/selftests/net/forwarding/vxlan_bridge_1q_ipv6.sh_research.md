# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_ipv6.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_ipv6.sh`
Purpose: IPv6-underlay, dual-stack payload version of the VLAN-aware 802.1q VXLAN bridge test.

Important symbols/configuration: Hosts carry both IPv4 and IPv6 on VLAN 10 and VLAN 20. `switch_create` installs IPv6 VTEP devices with `udp6zerocsum*`, plus clsact qdiscs on `$rp1` and `$swp1` for path verification. `ping_ipv4` and `ping_ipv6` confirm encapsulation/decapsulation for each VLAN. Flood/unicast/PVID logic mirrors the IPv4 version but uses ICMPv6 counters and IPv6 destination matching where applicable.

Dependencies: `lib.sh`, `tc_common.sh`, `ip`, `bridge`, `tc`, `$MZ`.

Integration role: Extends 1q VXLAN validation to IPv6 transport with explicit checks that both VLANs and both payload families survive the path correctly.

Risks: The test matrix is larger but there is no learning test here; coverage centers on reachability/flood/PVID. As with the IPv4 version, temporary VLAN untagging on `$swp2` is critical to comparable counter collection.

Study notes: The path-verification logic uses `protocol 802.1q` flower matches on `$swp1` egress to prove decapsulated tagged traffic emerges with the expected L3 headers.
