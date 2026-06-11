# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/l2t.c

Source group: `group-002430-2b840a6f6ff1`
Grouped report: `Docs/researches/groups/group-002430-2b840a6f6ff1_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb3/l2t.c`
- Purpose: implements the offload Layer-2 table (L2T), which caches neighbour-to-hardware-L2 entries, manages ARP/NDP resolution state, and queues offload packets until destination MAC resolution is complete.
- Important symbols: entry states are `L2T_STATE_VALID`, `STALE`, `RESOLVING`, `UNUSED` from `l2t.h`. `t3_l2t_get()` resolves or allocates entries keyed by destination IP, interface index, and SMT index. `t3_l2t_send_slow()` handles the non-fast path when resolution is incomplete or stale.
- Core mechanisms: `setup_l2e_send_pending()` emits `CPL_L2T_WRITE_REQ`, copies `neigh->ha` into both software and hardware state, then flushes queued packets. `alloc_l2e()` scavenges free entries using `d->rover` and can recycle hash-linked inactive entries. `t3_l2t_update()` reacts to neighbour state changes and either programs hardware or drains failed packets through `handle_failed_resolution()`.
- Dependencies: relies on Linux neighbour/dst/vlan APIs, `jhash`, `sk_buff` queues, and offload send path `cxgb3_ofld_send()`. Wire encoding depends on `t3_cpl.h` and `firmware_exports.h`.
- Locking model: file comment is important. Table-wide `rwlock_t d->lock` protects lookup/allocation structure; each `l2t_entry` has its own spinlock for state and queue updates; refcount transitions can recycle entries, so `t3_l2e_free()` explicitly synchronizes with potential reallocation.
- Integration role: used by offload redirect and neighbour update code in `cxgb3_offload.c`; provides the address-resolution bridge between Linux routing/neighbour state and Chelsio hardware lookup tables.
- Risks: `t3_l2t_get()` casts `neigh->primary_key` to `u32`, so this visible implementation is IPv4-centric. Packet queueing during `RESOLVING` plus retry-on-allocation-failure is subtle and could be fragile under memory pressure. Entry recycling while refs hit zero is correct only if all callers honor `l2t_hold()`/`l2t_release()`.
- Study notes: follow one path end-to-end: `t3_l2t_get()` allocates, `l2t_send()` fast/slow-dispatches, `t3_l2t_update()` completes resolution, and `l2t_release()` eventually frees/recycles.
