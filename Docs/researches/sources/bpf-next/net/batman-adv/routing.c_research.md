# Research: sources/bpf-next/net/batman-adv/routing.c

Source group: `group-004029-9464dcd0383e`
Grouped report: `Docs/researches/groups/group-004029-9464dcd0383e_research.md`

## `sources/bpf-next/net/batman-adv/routing.c`
- Purpose: ingress-side packet validation, per-type receive handling, route updates, next-hop selection, and limited packet rewriting for B.A.T.M.A.N. unicast/broadcast/ICMP/multicast/fragment traffic.
- Important symbols: `_batadv_update_route()` swaps `orig_ifinfo->router` under `neigh_list_lock`; `batadv_find_router()` implements router selection plus optional bonding round-robin across `orig_node->ifinfo_list`; `batadv_check_unicast_ttvn()` and `batadv_reroute_unicast_packet()` handle TT-version mismatch and roaming reroute; `batadv_recv_*()` functions are the main per-packet handlers.
- Dependencies/config: tightly coupled to originator tables, translation table, DAT, BLA, fragmentation, TVLV, and `algo_ops->neigh` comparator hooks; multicast receive is compiled only with `CONFIG_BATMAN_ADV_MCAST`.
- Integration role: this is the core receive/routing layer between low-level packet dispatch and higher-level subsystems like TT, DAT, TP meter, and mesh interface delivery.
- Risks/study notes: heavy RCU/refcount/spinlock interplay around routers and bonding candidates; handlers consume `skb` on many branches, so ownership is subtle; TTVN-based rerouting is correctness-critical for roaming; return-code translation between `NET_XMIT_*` and `NET_RX_*` is inconsistent enough to warrant close review, especially in ICMP TTL-exceeded handling.
