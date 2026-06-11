# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lag.c

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_lag.c`
- Purpose: large SR-IOV-aware link aggregation implementation. It tracks bonding state from netdev notifiers, manages switch resources and recipes, moves VF scheduling nodes and queues between ports during failover/reset, and coordinates switchdev/eswitch/RDMA side effects.
- Important symbols: `struct ice_lag` state is manipulated through notifier-driven flows such as `ice_lag_changeupper_event()`, `ice_lag_info_event()`, and `ice_lag_process_event()`. Initialization is `ice_init_lag()`, teardown `ice_deinit_lag()`, reset rebuild `ice_lag_rebuild()`.
- Feature gating: `ice_lag_init_feature_support_flag()` enables `ICE_F_ROCE_LAG`, `ICE_F_SRIOV_LAG`, and `ICE_F_SRIOV_AA_LAG` based on firmware caps plus package support for lport extraction (`ice_pkg_has_lport_extract()`).
- Hardware/programming role: installs custom switch recipes and rules (`ice_create_lag_recipe()`, `ice_lag_cfg_fltr()`, `ice_lag_cfg_lp_fltr()`), manipulates SWIDs (`ice_lag_primary_swid()`, `ice_lag_set_swid()`), adjusts prune lists, and issues scheduler/queue move commands such as `ice_aq_cfg_lan_txq()` and `ice_aq_move_sched_elems()`.
- Bond modes: supports active-backup and active-active. Active-backup tracks a single `active_port`; active-active maintains `port_bitmap`, placeholder secondary VSIs in `sec_vf[]`, and per-VF queue homes in `q_home[][]`.
- Dependencies: extensive reliance on ICE scheduler/VSI/QoS/switchdev helpers, netdevice bonding notifier APIs, workqueues, and eswitch representor state. Many operations are tied to `pf->lag_mutex`.
- Integration role: this is the coordination layer allowing VF/SR-IOV behavior to remain functional and steer traffic correctly while PF netdevices are bonded.
- Risks: very stateful and cross-device; correctness depends on notifier order, matching DCB configs, switchdev state, and resource symmetry between two PFs. Queue/node migration has many partial-failure points and often logs warnings rather than rolling back. Several paths assume exactly two ICE members in the bond.
- Study notes: start with `ice_lag_process_event()` to see event dispatch, then `ice_lag_chk_comp()` for eligibility rules, then either `ice_lag_monitor_act_bkup()` or `ice_lag_monitor_act_act()` for runtime movement logic. Reset-specific helpers are `ice_lag_prepare_vf_reset()`, `ice_lag_complete_vf_reset()`, and `ice_lag_rebuild()`.
