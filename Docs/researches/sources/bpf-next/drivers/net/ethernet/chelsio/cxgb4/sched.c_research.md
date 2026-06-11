# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/sched.c

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/sched.c`
- Purpose: software manager for Chelsio hardware scheduling classes, including class allocation/free, binding queues or ETHOFLD flowc contexts to classes, and firmware programming.
- Important symbols: `t4_sched_class_fw_cmd()` wraps `t4_sched_params()` add/del; `t4_sched_bind_unbind_op()` uses either firmware params (`EQ_SCHEDCLASS_ETH`) for normal queues or `cxgb4_ethofld_send_flowc()` for ETHOFLD flow-control bindings; `cxgb4_sched_class_bind()/unbind()` are public bind APIs; `cxgb4_sched_class_alloc()/free()` manage class lifetime and reuse; `t4_init_sched()` / `t4_cleanup_sched()` manage per-port scheduler tables.
- Dependencies: `sched.h` structs, port `sched_tbl`, queue context IDs from `sge_eth_txq`, scheduler firmware API `t4_sched_params`, link speed query `t4_get_link_params`.
- Integration role: common substrate used by tc matchall egress policing and mqprio offload.
- Risks: class reuse is only allowed for flow-mode classes and depends on exact param matching; free path resets class max rate back to link speed; bind/unbind walks linked lists of entries and depends on refcount balance for auto-free.
- Study notes: there are two distinct binding domains: ordinary NIC tx queue contexts and ETHOFLD flowc TIDs.
