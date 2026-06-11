# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_flower.c

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_flower.c`
- Purpose: translates `tc flower` matches/actions into Chelsio hardware filter specifications, manages rule lifecycle, and maintains hardware stats polling for installed flower rules.
- Important symbols: `pedits[]` maps pedit offsets into `struct ch_filter_specification`; `cxgb4_natmode_config_array[]` translates edited NAT tuple fields into supported HW NAT modes; `cxgb4_process_flow_match()` fills match fields; `cxgb4_validate_flow_match()` and `cxgb4_validate_flow_actions()` reject unsupported keys/actions; `cxgb4_flow_rule_replace()/destroy()` program filters; `cxgb4_tc_flower_replace()/destroy()/stats()` expose the tc entry points; `ch_flower_stats_handler()` polls counters via timer/workqueue.
- Dependencies: Linux flow dissector/action APIs, `rhashtable`, timer/workqueue infrastructure, cxgb4 filter programming (`cxgb4_get_free_ftid`, `__cxgb4_set_filter`, `cxgb4_del_filter`, `cxgb4_get_filter_counters`), chip-version gating via `CHELSIO_CHIP_VERSION`.
- Integration role: this is the main flower offload implementation and is shared with matchall for action translation; it also tracks max priority among hash filters through `tc_hash_tids_max_prio`.
- Risks: pedit handling relies on offset/mask encoding conventions and only supports narrow field subsets; rewrite actions are only valid with redirect, which is enforced in software; hash-priority recomputation walks the whole table and is subtle under concurrent churn; stats polling updates `last_used` from jiffies, so user-visible time is approximate.
- Study notes: the most important conceptual layer is `struct ch_filter_specification`; most helper code exists to populate that struct safely from tc semantics.
