# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_vlan_upper_pvid.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_vlan_upper_pvid.sh`
Purpose: checks PVID transitions when L3 lives on a bridge VLAN upper (`br1.10`) rather than on the bridge device.

Important symbols/configuration: `br1` starts with self VLAN 10 and upper `br1.10`; `pvid_set_unset()` toggles PVID on VLAN 10, `pvid_set_move()` moves PVID from 10 to 20. Both are followed by forwarding tests expecting no breakage.

Dependencies: `lib.sh`, `bridge vlan`, VLAN upper creation.

Integration role: targeted regression for bridge PVID mutations with an existing routed VLAN upper.

Risks/study notes: `shuffle_vlan()` is a stub and unused; since no VLAN 20 upper or port membership is created, `pvid_set_move()` is checking that changing bridge self PVID does not invalidate the existing routed VLAN upper path.
