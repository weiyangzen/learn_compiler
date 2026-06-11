# Research: sources/bpf-next/net/bridge/br_vlan_tunnel.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/br_vlan_tunnel.c`
Purpose: maintains per-port VLAN-to-tunnel metadata mappings and applies them on ingress and egress for bridge VLAN tunnel support.

Important symbols/configuration: `br_vlan_tunnel_rht_params` indexes VLANs by `tinfo.tunnel_id`; `__vlan_tunnel_info_add()`, `vlan_tunnel_info_del()`, and flush/init/deinit manage metadata lifetime; `br_handle_ingress_vlan_tunnel()` converts tunnel metadata to VLAN tags; `br_handle_egress_vlan_tunnel()` strips bridge VLAN tags and attaches `metadata_dst`.

Dependencies and integration: uses `metadata_dst`, `ip_tunnel_info`, `dst_metadata`, per-VLAN groups from bridge core, and is invoked by bridge VLAN ingress/egress handling in `br_vlan.c`; interacts with backup next-hop IDs via `BR_INPUT_SKB_CB(skb)->backup_nhid`.

Risks: tunnel metadata lifetime mixes RCU pointers, dst reference counting, and rhashtable membership; egress path mutates skb tag state and has QinQ-specific behavior, so encapsulation bugs can be subtle; feature only makes sense for ports with `BR_VLAN_TUNNEL`.

Study notes: the key model is “lookup by tunnel ID on ingress, lookup by VLAN on egress.” The special-case comment around 802.1ad/QinQ explains why this code does not use a generic VLAN pop helper.
