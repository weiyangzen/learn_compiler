# Research: sources/bpf-next/net/8021q/vlan_gvrp.c

Source group: `group-004024-cb8645f78df3`
Grouped report: `Docs/researches/groups/group-004024-cb8645f78df3_research.md`

## `sources/bpf-next/net/8021q/vlan_gvrp.c`
- Purpose: VLAN-specific binding of generic GARP to GVRP.
- Important symbols: multicast address `GARP_GVRP_ADDRESS`, `vlan_gvrp_app`, wrappers `vlan_gvrp_request_join/leave()`, applicant init/uninit, module-global init/uninit.
- Dependencies: `<net/garp.h>`, VLAN private data.
- Integration role: when enabled on an 802.1Q VLAN device, requests join/leave for the VLAN ID on the real device’s GARP applicant.
- Risks: silently no-ops for 802.1ad VLANs; functionality depends entirely on generic GARP machinery and caller-set `VLAN_FLAG_GVRP`.
- Study notes: attribute payload is the VLAN ID in network byte order.
