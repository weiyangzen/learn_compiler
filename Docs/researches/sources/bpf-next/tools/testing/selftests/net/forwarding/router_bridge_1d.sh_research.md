# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_1d.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/router_bridge_1d.sh`
Purpose: tests classic 802.1d bridges used as routed SVIs via separate VLAN upper devices on one physical port.

Important symbols/configuration: `h1_create()` creates host VLAN uppers `100` and `200`; `router_create()` creates `$swp1.100`/`$swp1.200`, then bridges `br1`/`br2` with `vlan_filtering 0`, each carrying a distinct routed subnet. `config_remaster()` temporarily detaches both VLAN uppers from their bridges and reattaches them.

Dependencies: `lib.sh` VLAN and VRF helpers plus `ip` commands. The topology relies on VLAN upper netdevices rather than bridge VLAN filtering.

Integration role: covers the “bridge-per-VLAN” model and confirms remastering VLAN uppers does not disturb dual-subnet routing.

Risks/study notes: teardown order matters because addresses live on bridge devices while traffic enters via VLAN uppers; duplicate pattern with IPv4/IPv6 routes makes this a good reference for 1d-vs-1q behavioral differences.
