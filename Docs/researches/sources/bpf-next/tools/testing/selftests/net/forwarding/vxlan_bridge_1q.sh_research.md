# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q.sh`
Purpose: IPv4 selftest for VLAN-aware 802.1q bridge VXLAN with two VNIs mapped to VLAN 10 and VLAN 20, validating per-VLAN flood/unicast behavior, config reapply, learning, and PVID handling.

Important symbols/configuration: `h1_create`/`h2_create` create VLAN subinterfaces on end hosts. `switch_create` builds `br1` with `vlan_filtering 1`, `vx10` VNI 1000 mapped to VID 10 and `vx20` VNI 2000 mapped to VID 20. `vxlan_flood_test` tracks five counters: local host plus both VNIs in both remote namespaces. `test_pvid` toggles VLAN membership/PVID on `vx10` to confirm remote flooding depends on mapped ingress VID state. `test_learning` enables learning and ageing on both VXLAN devices.

Dependencies: `lib.sh`, `ip`, `bridge`, `tc`, `$MZ`.

Integration role: Main VLAN-aware VXLAN regression for per-VLAN forwarding semantics and learning across multiple remote VTEPs.

Risks: Packet classification assumes packets reach local host tagged but VXLAN devices untagged; the test mutates `$swp2` untagging temporarily to normalize capture behavior. Learning and PVID tests are highly stateful and timing-sensitive.

Study notes: Unlike the 1d case, unicast FDB programming includes `vlan $vid` on the bridge side, which is the key distinction to follow when reading failures.
