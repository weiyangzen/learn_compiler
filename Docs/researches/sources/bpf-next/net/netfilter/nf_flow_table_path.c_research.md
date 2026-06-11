# Research: sources/bpf-next/net/netfilter/nf_flow_table_path.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_flow_table_path.c`
- Purpose: computes forwarding path metadata for a conntrack-backed flow, including dst entries, ingress/egress interface mapping, VLAN/PPPoE/tunnel path details, and whether direct L2 forwarding is possible.
- Important symbols: `nft_xmit_type()`, `nft_default_forward_path()`, `nft_dev_fill_forward_path()`, `nft_dev_path_info()`, `nft_flow_tunnel_update_route()`, `nft_dev_forward_path()`, `nft_flow_route()`.
- Key struct: `nft_forward_info` accumulates derived egress info such as encapsulation stack, tunnel endpoints, L2 source/destination addresses, GSO requirement, and chosen `xmit_type`.
- Dependencies: nftables packet context, route lookup `nf_route()`, device path introspection (`dev_fill_forward_path()`), neighbour resolution, bridge/VLAN/PPPoE/tunnel device path types.
- Integration role: called during flow setup to populate `nf_flow_route`, which `nf_flow_table_core.c` then copies into persistent `flow_offload_tuple` route state.
- Risks: direct-forward eligibility depends on device/path type filtering; unsupported path types null out `indev`; tunnel route replacement releases prior `dst`; encapsulation depth is capped by `NF_FLOW_TABLE_ENCAP_MAX`.
- Study notes: this file explains where stored `encap`, `tun`, `h_source`, `h_dest`, `needs_gso_segment`, and `xmit_type` fields originate.
