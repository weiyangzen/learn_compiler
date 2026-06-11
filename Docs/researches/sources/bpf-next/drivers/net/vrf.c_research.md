# Research: sources/bpf-next/drivers/net/vrf.c

Source group: `group-002715-9a12cace6b2e`
Grouped report: `Docs/researches/groups/group-002715-9a12cace6b2e_research.md`

## `sources/bpf-next/drivers/net/vrf.c`
- Purpose: Linux VRF virtual netdevice implementation. It creates an L3 master device that steers ingress/egress traffic into a VRF-specific routing table and manages enslaved interfaces, FIB rules, and per-netns VRF policy.
- Important symbols/config: `struct net_vrf`, `struct vrf_map`, `vrf_xmit`, `vrf_l3_rcv`, `vrf_l3_out`, `vrf_rtable_create`, `vrf_rt6_create`, `vrf_newlink`, `vrf_add_slave`/`vrf_del_slave`, `vrf_map_register_dev`, `vrf_fib_rule`, and the `strict_mode` sysctl. `FIB_RULE_PREF`, `HT_MAP_BITS`, and the per-netns `vrf_net_id` anchor policy/state.
- Dependencies/integration: tightly integrated with rtnetlink, l3mdev hooks, IPv4/IPv6 routing, netfilter hooks, neighbor output, sysctl, and per-net namespaces. It registers an RTNL link type (`"vrf"`) and a table-lookup callback for l3mdev.
- Risks: packet handling rewrites `skb->dev`, `skb_iif`, `dst`, and conntrack state across netfilter/routing transitions; mistakes here can cause loops, wrong table lookups, or duplicated packet taps. Strict-mode enforcement depends on the `vrf_map` bookkeeping staying exact under add/remove races. IPv6 has separate link-scope/NDISC exceptions that are easy to overlook.
- Study notes: there are two major concerns interleaved here: control plane (`newlink`, slave management, FIB rules, sysctl strict mode) and data plane (`vrf_ip*_out`, `vrf_ip*_rcv`, `vrf_finish_output*`). Follow them separately.
