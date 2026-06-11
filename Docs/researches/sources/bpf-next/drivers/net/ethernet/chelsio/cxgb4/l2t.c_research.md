# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/l2t.c

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/l2t.c`
- Purpose: manages the software shadow of the hardware Layer-2 Table (L2T), neighbor resolution state, pending packet queues, and switching-only MAC entries.
- Important symbols: `struct l2t_data` flexible table; hash functions `arp_hash()` / `ipv6_hash()` keep IPv4 and IPv6 in separate bucket halves; `write_l2e()` sends `CPL_L2T_WRITE_REQ`; `cxgb4_l2t_send()` sends immediately, queues during resolution, or triggers neighbor revalidation; `cxgb4_l2t_get()` finds or allocates an entry keyed by nexthop, ifindex, vlan, and logical port; `t4_l2t_update()` reacts to neighbor changes; `t4_l2t_alloc_switching()` allocates un-hashed entries for switching filters; `t4_init_l2t()` allocates the table; debugfs support is in `t4_l2t_fops`.
- Dependencies: neighbour subsystem, skb queues, offload transmit `t4_ofld_send`, CPL message definitions, debugfs/seq_file, port/vlan metadata from `netdev2pinfo()` and VLAN helpers.
- Integration role: shared offload infrastructure for any path needing resolved destination MAC programming, including generic offload traffic and switching filters.
- Risks: correctness depends on careful interplay of table lock, per-entry spinlock, and refcounts; unresolved packets can queue on `arpq`; switching entries are intentionally invisible to normal neighbor updates; synchronous vs asynchronous `L2T_WRITE_REQ` handling affects when queued packets are released.
- Study notes: the entry is simultaneously a hardware shadow record, a hash-chain node, and a hash bucket head; that dual use explains some unusual field layout and allocation logic.
