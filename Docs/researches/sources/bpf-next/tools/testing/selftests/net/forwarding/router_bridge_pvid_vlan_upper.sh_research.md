# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_pvid_vlan_upper.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_pvid_vlan_upper.sh`
Purpose: validates that creating and deleting a VLAN upper on the same VLAN as the bridge PVID does not disturb L3 forwarding.

Important symbols/configuration: `br1` is created with `vlan_filtering 1 vlan_default_pvid 0`, then self VLAN 10 is added as `pvid untagged`; `shuffle_pvid()` creates `br1.10` with an arbitrary IPv4 address and destroys it again.

Dependencies: `lib.sh` for VRF/VLAN/address helpers, `bridge vlan` CLI, and VLAN upper creation.

Integration role: narrow regression test for bridge-internal PVID handling when a same-VLAN upper device appears/disappears.

Risks/study notes: the comment explicitly states the upper is created only to force an L3 netdevice; failures likely indicate bridge VLAN bookkeeping leaks between self-VLAN state and upper-device state.
