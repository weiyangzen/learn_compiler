# Research: sources/bpf-next/net/openvswitch/flow_netlink.c

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/flow_netlink.c`
- Purpose: converts between nested OVS netlink attributes and internal flow keys, masks, tunnel metadata, NSH metadata, and action lists.
- Important symbols: parsers `parse_flow_nlattrs()`, `ovs_nla_get_match()`, `ovs_nla_get_flow_metadata()`, encoders `ovs_nla_put_key()`, `ovs_nla_put_actions()`, action copier `ovs_nla_copy_actions()`, tunnel helpers `ip_tun_from_nlattr()` / `ip_tun_to_nlattr()`, NSH helpers `nsh_hdr_from_nlattr()` / `nsh_key_put_from_nlattr()`.
- Dependencies: depends on `flow.h`, `flow_netlink.h`, `drop.h`, `datapath.h`, conntrack helpers, and many kernel tunnel protocols (`geneve`, `vxlan`, `erspan`).
- Integration role: this is the userspace/kernel ABI translation layer for OVS flow programming and action installation.
- Risks: large validation surface. Attribute length tables (`ovs_key_lens`, `ovs_tunnel_key_lens`, `ovs_nsh_key_attr_lens`) must stay synchronized with UAPI enums and encoders. Exact-match mask synthesis copies key nlattrs and force-fills values to `0xff`, which is clever but fragile if new attrs have special semantics.
- Risks: action copying rewrites some actions into internal forms (`SET` to `SET_TO_MASKED`, nested sample/clone/check_pkt_len/dec_ttl expansions, tunnel-info actions with allocated `metadata_dst`). Free paths must mirror every transformed action type.
- Study notes: `match_validate()` derives which key/mask attrs are legal from the parsed packet type and protocol, rather than trusting userspace. `actions_may_change_flow()` drives deferred execution decisions for sample/clone/check_pkt_len branches.
