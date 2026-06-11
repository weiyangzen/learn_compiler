# Research: sources/bpf-next/net/netfilter/nf_conntrack_proto.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_proto.c`
- Purpose: central conntrack protocol glue for IPv4/IPv6/bridge hook registration, helper/seqadj invocation at confirm time, `SO_ORIGINAL_DST` socket options, and per-net enable/disable logic.
- Important symbols/config: `nf_ct_l4proto_find()`, `nf_confirm()`, IPv4/IPv6 `*_conntrack_ops`, `getorigdst()`/`ipv6_getorigdst()`, `nf_ct_netns_get()/put()`, bridge register/unregister. Feature paths are gated by `CONFIG_SYSCTL`, `CONFIG_IPV6`, `CONFIG_NF_CT_PROTO_*`, and bridge support.
- Dependencies/integration: sits between netfilter hook registration and per-L4 trackers (`tcp`, `udp`, `icmp`, `gre`, etc.). It also enables defrag helpers, bridge conntrack hooks, and resets some TCP window state when hooks are first enabled.
- Risks/study notes: `nf_confirm()` skips helper/seqadj work for VRF postrouting and `IP_CT_RELATED_REPLY`. Bridge enablement uses `request_module("nf_conntrack_bridge")` with a retry path. `getorigdst*()` only support TCP/SCTP and read live socket fields under `lock_sock()`.
