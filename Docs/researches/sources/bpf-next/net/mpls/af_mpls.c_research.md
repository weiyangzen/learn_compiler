# Research: sources/bpf-next/net/mpls/af_mpls.c

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mpls/af_mpls.c`
- Purpose: core AF_MPLS implementation for Linux MPLS forwarding, LFIB route management, per-netns/per-device MPLS configuration, rtnetlink control plane, and packet receive/transmit path.
- Important symbols/config: `MAX_MPLS_ROUTE_MEM` caps per-route allocation; `MAX_MP_SELECT_LABELS` bounds entropy/hash inspection; sysctls `platform_labels`, `ip_ttl_propagate`, `default_ttl`; per-device sysctl `input`; `mpls_route_config` is the parsed netlink route spec.
- Data path: `mpls_forward()` decodes top label, looks up `mpls_route`, selects nexthop via `mpls_select_multipath()`, decrements TTL, optionally does PHP via `mpls_egress()`, pushes replacement labels, and transmits with `neigh_xmit()`.
- Control plane: `rtm_to_route_config()`, `mpls_route_add()`, `mpls_route_del()`, `mpls_dump_routes()`, `mpls_getroute()`, and `rtmsg_lfib()` implement add/delete/query/dump/notify for MPLS routes through rtnetlink.
- Concurrency/dependencies: route table is RCU-published and seqcount-protected for readers; mutations use `net->mpls.platform_mutex`; nexthop liveness updates come from netdevice notifier events and are read with `READ_ONCE()`.
- Integration role: central glue for MPLS with netdevice lifecycle, netns lifecycle, sysctl, packet-type registration, rtnl family ops, and optional GRE encapsulation ops.
- Risks/study notes: high complexity around RCU plus cloned route replacement during `NETDEV_UNREGISTER`; label parsing is strict and rejects reserved/invalid encodings; multipath selection hashes only up to 4 labels plus limited IP payload context; route resizing prepopulates implicit-null labels 0/2 on loopback and must preserve notifier/RCU correctness.
