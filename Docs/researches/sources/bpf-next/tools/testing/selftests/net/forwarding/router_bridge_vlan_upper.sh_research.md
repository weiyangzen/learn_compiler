# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_vlan_upper.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_vlan_upper.sh`
Purpose: tests routing where the router endpoints are bridge VLAN upper devices (`br1.555`, `br1.777`) rather than addresses on the bridge base device.

Important symbols/configuration: `router_create()` creates `br1` with VLAN filtering, installs self VLANs 555/777, adds per-port VLAN membership, then creates VLAN uppers `br1.555` and `br1.777` with addresses. `respin_config()` temporarily removes both ports from the bridge, re-adds them, and reapplies VLAN membership.

Dependencies: `lib.sh`, VLAN upper helpers, `bridge vlan`, standard `ip link`.

Integration role: covers the “router on bridge VLAN netdevice” model, distinct from bridge self-address tests elsewhere in this group.

Risks/study notes: `respin_config()` does not explicitly delete/recreate VLAN uppers, so the test is about lower-device remastering preserving upper-device forwarding; ordering of VLAN re-add after remaster is essential.
