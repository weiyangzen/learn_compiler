# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sched.c

Source group: `group-002505-42d29453a316`
Grouped report: `Docs/researches/groups/group-002505-42d29453a316_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_sched.c`
- Purpose: implements the ICE Tx scheduler software database plus firmware-facing control path for topology management, VSI/queue insertion, aggregator support, and rate-limiter profile management.
- Important symbols/configuration:
  - Tree construction and lookup: `ice_sched_add_root_node`, `ice_sched_add_node`, `ice_sched_find_node_by_teid`, `ice_free_sched_node`.
  - AQ wrappers for scheduler firmware commands: `ice_aq_*sched*`, `ice_aq_rl_profile`, `ice_aq_get_dflt_topo`, `ice_aq_query_sched_res`.
  - Layer logic: `ice_sched_get_qgrp_layer`, `ice_sched_get_vsi_layer`, `ice_sched_get_agg_layer`; behavior depends on `hw->num_tx_sched_layers` and `hw->sw_entry_point_layer`.
  - VSI/queue topology growth: `ice_sched_cfg_vsi`, `ice_sched_add_vsi_to_topo`, `ice_sched_update_vsi_child_nodes`, `ice_sched_get_free_qparent`.
  - Aggregators: `ice_cfg_agg`, `ice_move_vsi_to_agg`, `ice_sched_add_agg_cfg`, `ice_sched_rm_agg_cfg`.
  - Rate limiting: RL profile caching/refcounting via `pi->rl_prof_list[]`, `ice_sched_add_rl_profile`, `ice_sched_set_node_bw_lmt`, `ice_cfg_q_bw_lmt`, `ice_cfg_vsi_bw_lmt_per_tc`.
  - Replay/recovery: `ice_sched_replay_agg`, `ice_replay_vsi_agg`, `ice_sched_replay_q_bw`.
- Dependencies:
  - Firmware/admin queue ABI (`ice_aq_send_cmd`, `ice_aqc_*` structs/opcodes).
  - Core driver state (`ice_hw`, `ice_port_info`, `ice_vsi_ctx`, `ice_sched_node`), xarray IDs, kernel lists/mutexes, `devm_*` allocators, register IO via `rd32`.
  - Assumes callers honor lock contracts around `pi->sched_lock`; many helpers document this but do not enforce it.
- Integration role:
  - Boot/reset path queries resource allocation and default topology, builds SW tree, removes firmware default nodes, then exposes mutation APIs for higher-level VSI/VF/queue configuration code.
  - Acts as the persistence layer for scheduler replay after reset by saving BW/aggregator/VSI metadata in software-side lists and context structs.
- Risks:
  - HW/SW divergence is possible on mid-function failure after firmware mutation but before full SW bookkeeping completes, especially in `ice_sched_add_elems`, move paths, and replay paths.
  - Recursive tree walks are safe only because hardware depth is bounded; correctness depends on that invariant.
  - EIR and SRL are explicitly mutually exclusive; incorrect caller sequencing would otherwise corrupt node semantics.
  - Mixed `devm_kfree`/`kfree` ownership is deliberate but easy to get wrong when modifying allocation sites.
  - Several functions return generic `-EIO` after partial progress, so recovery/debugging depends on logs.
- Study notes:
  - Read in this order: `ice_sched_init_port` -> node add/remove helpers -> VSI growth/removal -> aggregator move logic -> RL profile lifecycle -> replay helpers.
  - The key mental model is a bounded per-port scheduler tree indexed by TEID, with sibling lists used for same-layer scans and xarray IDs used for software naming/tracking.
