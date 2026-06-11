# Research: sources/bpf-next/net/openvswitch/flow_netlink.h

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/flow_netlink.h`
- Purpose: public internal header for flow netlink encode/decode helpers.
- Important symbols: declarations for `ovs_match_init()`, `ovs_nla_get_match()`, `ovs_nla_put_key()`, `ovs_nla_copy_actions()`, `ovs_nla_put_actions()`, UFID helpers, and `nsh_hdr_from_nlattr()`.
- Dependencies: includes `flow.h` and core netlink/tunnel headers.
- Integration role: used by datapath/flow-management code to parse userspace flow definitions and serialize flows back out.
- Risks: header is thin, but exported function set defines the module boundary for flow programming logic; signature changes ripple widely.
- Study notes: `ovs_tun_key_attr_size()` and `ovs_key_attr_size()` are sizing helpers for skb allocation before netlink serialization.
