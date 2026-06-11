# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_symmetric.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_symmetric.sh`
Purpose: IPv4 symmetric VXLAN L3VNI/L2VNI selftest combining tenant VNIs for VLAN 10/20 with a separate routed VNI 4001 for cross-VTEP routing.

Important symbols/configuration: Similar topology to `vxlan_asymmetric.sh`, but `switch_create` and `ns_switch_create` add `vx4001`/`vlan4001` alongside `vx10`/`vx20`. `l2_vni_init` seeds tenant MAC/neighbor state on VNIs 1010 and 1020. `l3_vni_init` seeds FDB, neighbor, and host routes through `vlan4001` toward remote VTEP loopback IPs, using `onlink` routes in `vrf-green`.

Dependencies: `lib.sh`, `ip`, `bridge`, `tc`-style helpers indirectly, and standard namespace/VRF tooling.

Integration role: Validates symmetric VXLAN routing, where both endpoints share a dedicated L3 VNI for routed host reachability instead of relying on purely local SVIs.

Risks: Success depends on both L2 and L3 control-plane seeding. `vx4001` intentionally has no `remote` in creation; actual remote resolution comes from FDB/neighbor state, which is easy to overlook.

Study notes: This script is the clean contrast to the asymmetric version: routed cross-subnet traffic is carried over VNI 4001 instead of terminating only on local SVIs.
