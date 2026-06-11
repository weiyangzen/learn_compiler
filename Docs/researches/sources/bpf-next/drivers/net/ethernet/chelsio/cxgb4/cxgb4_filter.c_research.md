# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_filter.c

Source group: `group-002434-6539f8699229`
Grouped report: `Docs/researches/groups/group-002434-6539f8699229_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_filter.c`
Purpose: implements Chelsio hardware filter lifecycle for TCAM/HPFILTER/hash regions: validation, slot allocation, firmware/CPL work request construction, TCB post-configuration, counter reads, async reply handling, and cleanup.

Important symbols/configuration:
- `validate_filter()` gates user filter specs against adapter TP config (`ingress_config`, `filter_mask`, `vlan_pri_map`), chip generation, PF/VF/VLAN field overlap, and action constraints.
- `cxgb4_get_free_ftid()`, `cxgb4_set_ftid()`, `cxgb4_set_hpftid()` and clear counterparts manage bitmap-backed slot ownership, with IPv6 consuming 2 slots on T6 and 4 on pre-T6.
- `set_filter_wr()` builds `fw_filter_wr`/`fw_filter2_wr`; `cxgb4_set_hash_filter()` instead builds active-open CPLs (`mk_act_open_req*`) for exact-match hash filters.
- `configure_filter_tcb()`, `set_tcb_field()`, `set_nat_params()` patch runtime TCB state for hit counters, MAC/VLAN rewrite, direct/drop/loopback actions, and NAT modes after a filter exists.
- `filter_rpl()`, `hash_filter_rpl()`, `hash_del_filter_rpl()` complete the async state machine and drive `filter_ctx` completions.

Dependencies/integration:
- Depends heavily on firmware/CPL definitions from `t4_msg.h`, `t4fw_api.h`, register/TCB constants from `t4_regs.h`/`t4_tcb.h`, and adapter/TID/filter structs from `cxgb4.h`.
- Integrates with resource managers: L2T (`t4_l2t_alloc_switching`, `cxgb4_l2t_release`), SMT (`cxgb4_smt_alloc_switching`, `cxgb4_smt_release`), CLIP (`cxgb4_clip_get/release`), encapsulation MAC filters, and TID/ATID tables from `cxgb4_main.c`.
- Event-queue consumers in `cxgb4_main.c` dispatch CPL replies into this file.

Risks:
- Many paths optimistically issue multiple `set_tcb_field()` writes without checking intermediate failures; error reporting is uneven outside initial WR submission.
- IPv4/IPv6 slot-sharing rules are subtle; misaligned or partially overlapping inserts are prevented, but correctness depends on bitmap alignment and `fs.type`.
- Hash and TCAM filters have different allocation/cleanup models; leaks are possible if failure paths miss paired releases, especially around encap MAC filters/CLIP/L2T/SMT.
- `clear_filter()` zeroes the entire `filter_entry`; callers must already have released bitmap ownership or external references.

Study notes:
- Read along the control flow `__cxgb4_set_filter()` / `__cxgb4_del_filter()` first, then the async completions.
- Distinguish three regions: HPFILTER (ordered priority), HASH (exact-match), normal FILTER (ordered priority after hash miss).
- The filter “ID” seen by callers is not always the hardware `tid`; code frequently translates between table index, base offsets, and actual TID.
