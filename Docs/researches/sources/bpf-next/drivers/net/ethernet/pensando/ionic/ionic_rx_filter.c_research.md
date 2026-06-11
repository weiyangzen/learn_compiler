# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_rx_filter.c

Source group: `group-002612-ae69d9cceeb1`
Grouped report: `Docs/researches/groups/group-002612-ae69d9cceeb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_rx_filter.c`
- Purpose: maintains the `ionic_lif` software shadow of Rx filters, syncs it with firmware admin queue state, and replays filters after reset/reinit.
- Important symbols: `ionic_rx_filter_free`, `ionic_rx_filter_replay`, `ionic_rx_filter_save`, lookup helpers (`*_by_vlan`, `*_by_addr`, `*_rxsteer`), add/delete paths (`ionic_lif_filter_add`, `ionic_lif_filter_del`), and deferred reconciler `ionic_rx_filter_sync`.
- Dependencies: Linux `hlist`/spinlocks, `devm_kzalloc`, `hash_32`, endian helpers, admin queue helpers (`ionic_adminq_post_wait*`), and `lif->identity->eth.max_ucast_filters`.
- Integration role: this is the L2 filter state machine for VLAN/MAC programming. It stores the original add command in each `ionic_rx_filter`, so reset replay and later delete/sync operations can reuse the exact firmware payload.
- Risks: MAC hashing uses `*(u32 *)addr`, so bucket selection depends on only 4 of 6 bytes and assumes unaligned loads are acceptable; `MAC_VLAN` is only partially handled here; counters such as `nvlans`/`nucast`/`nmcast` track intended state more than guaranteed FW state because several FW delete/add errors are intentionally tolerated.
- Study notes: `NEW`/`OLD` entries are copied to temporary lists in `ionic_rx_filter_sync` so FW I/O happens outside the lock; VLAN capacity is learned opportunistically from `-ENOSPC`; replay rebuilds the `by_id` hash with new FW-assigned `filter_id` values.
