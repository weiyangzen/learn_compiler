# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lib.c

Source group: `group-002501-98471387447a`
Grouped report: `Docs/researches/groups/group-002501-98471387447a_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lib.c`

- Purpose: core VSI support library for the Intel ICE Ethernet driver. This file owns most `struct ice_vsi` lifecycle work: allocation, queue sizing/mapping, AQ context setup, RSS/FD configuration, interrupt/NAPI wiring, ring/stat allocation, traffic-class reconfiguration, teardown, and post-reset rebuild.
- Important symbols and flows:
  - Type/introspection helpers: `ice_vsi_type_str`, `ice_is_safe_mode`, `ice_is_rdma_ena`, `ice_pf_state_is_nominal`, `ice_is_recovery_mode`, `ice_is_feature_supported` plus feature bit setters/clearers/init.
  - VSI allocation/config: `ice_vsi_alloc` reserves a PF slot under `pf->sw_mutex`; `ice_vsi_cfg_def` performs the main staged setup; `ice_vsi_cfg` adds LAN scheduler config and ctrl-VSI bookkeeping; `ice_vsi_setup` is the external “allocate + configure + initial policy” entrypoint.
  - Hardware context building: `ice_set_dflt_vsi_ctx`, `ice_set_fd_vsi_ctx`, `ice_set_rss_vsi_ctx`, `ice_vsi_setup_q_map`, `ice_chnl_vsi_setup_q_map`, `ice_vsi_init`. These prepare AQ-visible VSI context and call `ice_add_vsi`/`ice_update_vsi`.
  - Queue/ring resources: `ice_vsi_set_num_qs`, `ice_vsi_get_qs`, `ice_vsi_put_qs`, `ice_vsi_alloc_arrays`, `ice_vsi_alloc_rings`, `ice_vsi_clear_rings`, `ice_vsi_free_arrays`, `ice_vsi_free_tx_rings`, `ice_vsi_free_rx_rings`.
  - Stats: `ice_vsi_alloc_stat_arrays`, `ice_vsi_alloc_ring_stats`, `ice_vsi_free_stats`, `ice_update_eth_stats`, ring-level update/fetch helpers using `u64_stats_*`.
  - Interrupts/NAPI: `ice_msix_clean_*`, `ice_vsi_cfg_msix`, `ice_vsi_release_msix`, `ice_vsi_free_irq`, `ice_write_intrl`, `ice_write_itr`, `ice_set_q_vector_intrl`, `ice_vsi_set_napi_queues`, `ice_vsi_clear_napi_queues`, `ice_napi_add`.
  - RSS/flow director: `ice_alloc_fd_res`, `ice_vsi_set_rss_params`, `ice_vsi_cfg_rss_lut_key`, `ice_vsi_manage_rss_lut`, `ice_vsi_set_rss_flow_fld`, `ice_vsi_set_vf_rss_flow_fld`, `ice_vsi_clean_rss_flow_fld`, `ice_rss_clean`. `default_rss_cfgs[]` encodes default RSS hash profiles.
  - Runtime state transitions: `ice_vsi_close`, `ice_dis_vsi`, `ice_ena_vsi`, `ice_vsi_release`, `ice_vsi_delete`, `ice_vsi_free`, `ice_vsi_rebuild`, `ice_wait_for_reset`.
  - TC / mqprio / scheduler: `ice_vsi_set_tc_cfg`, `ice_vsi_cfg_tc_lan`, `ice_vsi_cfg_tc`, `ice_vsi_setup_q_map_mqprio`, `ice_vsi_cfg_netdev_tc`, `ice_set_agg_vsi`.
  - VLAN/security/link/bandwidth helpers: `ice_vsi_add_vlan_zero`, `ice_vsi_del_vlan_zero`, `ice_vsi_has_non_zero_vlans`, `ice_vsi_update_security`, `ice_vsi_ctx_set_antispoof`, `ice_vsi_update_local_lb`, `ice_set_min_bw_limit`, `ice_set_max_bw_limit`, `ice_set_link`, `ice_vsi_update_l2tsel`.
- Configuration/state dependencies:
  - Heavy dependence on PF/VSI/VF flags and bitmaps such as `ICE_FLAG_RSS_ENA`, `ICE_FLAG_FD_ENA`, `ICE_FLAG_TC_MQPRIO`, `ICE_FLAG_DCB_ENA`, `ICE_FLAG_ADV_FEATURES`, `ICE_VSI_DOWN`, `ICE_VSI_NEEDS_RESTART`.
  - Queue counts and vector counts are type-specific (`PF`, `VF`, `SF`, `CTRL`, `CHNL`, `LB`) and can be influenced by RSS enablement, VF requests, ADQ/mqprio, and user channel/descriptor tuning.
  - Uses devm-managed allocations for container arrays/VSI structs, but plain `kzalloc`/`kfree_rcu` for rings and per-ring stats.
- Integration role:
  - This is the hub layer between Linux netdev/NAPI/IRQ abstractions and ICE firmware/hardware AQ/register programming.
  - It coordinates with filter (`ice_fltr_*`), flow/RSS (`ice_add_rss_cfg`, `ice_rem_vsi_rss_cfg`), DCB (`ice_vsi_set_dcb_tc_cfg`), VLAN ops, scheduler (`ice_cfg_vsi_lan`, `ice_cfg_agg`, `ice_move_vsi_to_agg`), and reset/rebuild code.
- Risks and edge cases visible here:
  - `ice_vsi_get_qs` allocates Tx queues before Rx; if Rx allocation fails, this function returns without locally rolling back Tx allocation, so callers must unwind via `ice_vsi_put_qs`.
  - Many setup paths intentionally continue after RSS programming failures, meaning degraded-but-functional queueing is accepted.
  - Rebuild path ordering is subtle: coalesce state is captured after `ice_vsi_cfg_def` recreates vectors/rings, so correctness depends on those structures still carrying desired settings across decfg/recfg.
  - `ice_vsi_stop_tx_rings` rejects `vsi->num_txq > ICE_LAN_TXQ_MAX_QDIS` even when stopping a different ring set such as XDP; the guard is VSI-global, not `count`-based.
  - Queue-map math in `ice_vsi_setup_q_map` and `ice_vsi_setup_q_map_mqprio` must stay aligned with firmware encoding assumptions (`order_base_2`, contiguous map semantics, per-TC offset/count fields).
  - Channel VSI handling is highly special-cased: no generic array allocation, externally supplied base queues, VLAN prune inheritance from main VSI.
- Study notes:
  - Read this file as staged state machines: `alloc -> cfg_def -> cfg_tc_lan -> runtime -> release/rebuild`.
  - The most important invariants are ownership of `pf->vsi[idx]`, consistency between `alloc_*q`, `num_*q`, queue maps, and AQ `ctxt->info`.
  - If tracing bugs, follow the unwind labels in `ice_vsi_cfg_def`; they define expected rollback responsibilities.
