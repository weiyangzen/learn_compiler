# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/l2t.h

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/l2t.h`
- Purpose: declarations for L2T states, entry structure, skb callback metadata, and public L2T APIs.
- Important symbols: `VLAN_NONE`, `L2T_SIZE`, `enum` of L2T states including `L2T_STATE_SWITCHING`; `struct l2t_entry`; `struct l2t_skb_cb` and `t4_set_arp_err_handler()`; APIs like `cxgb4_l2t_get()`, `cxgb4_l2t_send()`, `t4_l2t_update()`, `t4_l2t_alloc_switching()`, `cxgb4_check_l2t_valid()`.
- Dependencies: Linux ethernet/spinlock/atomic types, `struct cpl_l2t_write_rpl`.
- Integration role: shared interface for other cxgb4 modules and external users of the L2T/offload transmit path.
- Risks: callers interact directly with refcounted mutable entries, so lifetime discipline (`cxgb4_l2t_release`) matters.
- Study notes: the state machine names here are essential for reading `l2t.c`.
