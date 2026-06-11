# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/smt.c

Source group: `group-002436-3410837b6fdc`
Grouped report: `Docs/researches/groups/group-002436-3410837b6fdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/smt.c`
- Purpose: manages SMT (Source MAC Table) entries used for switching filters/rules.
- Important symbols/configuration: `t4_init_smt()` allocates a 256-entry table and initializes per-entry locks/refcounts; `find_or_alloc_smte()` finds a reusable switching entry with matching source MAC or the first free slot; `t4_smt_alloc_switching()` reserves an entry, marks it `SMT_STATE_SWITCHING`, stores `pfvf`/`src_mac`, and programs hardware; `cxgb4_smt_release()` decrements refs and returns unused entries to `SMT_STATE_UNUSED`.
- Firmware integration: `write_smt_entry()` builds `CPL_SMT_WRITE_REQ`; T4/T5 program SMT in paired rows (`row = idx >> 1`, neighbor MAC copied from adjacent slot), while T6 programs a single entry per row. Requests are sent through `t4_mgmt_tx()` and replies are handled by `do_smt_write_rpl()`.
- Dependencies: depends on adapter state from `cxgb4.h`, CPL/FW layout from `t4_msg.h`/`t4fw_api.h`, and register/value definitions. Uses `adapter->sge.fw_evtq.abs_id` to route SMT write replies.
- Risks: linear table scan; public allocator hardcodes `pfvf` to `0x0`; success replies do not visibly transition state beyond what allocation set, while failures mark `SMT_STATE_ERROR`; T4/T5 paired-row writes reuse adjacent cached MAC state, so neighbor entry contents must already be coherent.
- Study notes: the lifecycle is allocate/reuse -> firmware write -> optional error mark in reply handler -> refcounted release. Compare with L2T-style resource management; the comment says this code is adapted from L2T logic.
