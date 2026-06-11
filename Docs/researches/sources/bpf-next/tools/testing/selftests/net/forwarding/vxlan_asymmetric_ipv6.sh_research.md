# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_asymmetric_ipv6.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_asymmetric_ipv6.sh`
Purpose: IPv6 counterpart of the asymmetric VXLAN test, validating dual-VNI bridge extension, remote reachability, and neighbor-discovery decapsulation under IPv6 transport and payloads.

Important symbols/configuration: Same structure as the IPv4 version, but `ping_ipv6` replaces `ping_ipv4`, and VXLAN devices use IPv6 underlay addresses with `udp6zerocsumrx`/`udp6zerocsumtx`. `ALL_TESTS` only includes `ping_ipv6` and `arp_decap`. `setup_prepare` additionally enables forwarding inside `ns1`.

Dependencies: `lib.sh`, `ip`, `bridge`, `tc`, `arping`. Runtime behavior relies on IPv6-capable helper functions such as `ping6_test`.

Integration role: Confirms the same asymmetric forwarding model works over IPv6 underlay/overlay, including decapsulation when remote neighbors are not preseeded.

Risks: Comments still say “ARP packets” in `arp_decap`, but the actual objects are IPv6 neighbors; readers must map this to ND behavior. Duplicate addressing on remote `vlan10`/`vlan10-v` and `vlan20`/`vlan20-v` is intentional but easy to misread.

Study notes: Compared with the IPv4 variant, this test drops ARP suppression coverage and focuses on reachability plus decap correctness. The VTEP routing remains explicit through the spine VRF rather than relying on general routing discovery.
