# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_ethtool.c

Source group: `group-002492-aa974734c119`
Grouped report: `Docs/researches/groups/group-002492-aa974734c119_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_ethtool.c`
- Purpose: implements the VF driver’s `ethtool_ops`, covering link reporting, stats, ring/coalesce settings, RSS hash configuration, queue/channel controls, and Flow Director rule management exposed through ethtool.
- Important symbols:
  - `struct iavf_stats`, `IAVF_STAT`, `IAVF_QUEUE_STAT`, `iavf_gstrings_stats`, `iavf_gstrings_queue_stats`: declarative stat metadata used to generate `-S` names and values.
  - `iavf_add_one_ethtool_stat`, `iavf_add_queue_stats`, `iavf_add_stat_strings`: generic helpers for safe stat extraction and string formatting.
  - `iavf_get_link_ksettings`: maps VF-reported link speed fields to ethtool output; uses `ADV_LINK_SUPPORT(adapter)` fast path and legacy `VIRTCHNL_LINK_SPEED_*` fallback.
  - Coalesce path: `__iavf_get_coalesce`, `iavf_set_itr_per_queue`, `__iavf_set_coalesce`; stores interrupt moderation in per-ring `itr_setting` and updates `q_vector->{rx,tx}.target_itr`.
  - Flow Director helpers: `iavf_fltr_to_ethtool_flow`, `iavf_ethtool_flow_to_fltr`, `iavf_add_fdir_fltr_info`, `iavf_add_fdir_ethtool`, `iavf_del_fdir_ethtool`.
  - Advanced RSS helpers: `iavf_adv_rss_parse_hdrs`, `iavf_adv_rss_parse_hash_flds`, `iavf_set_rxfh_fields`, `iavf_get_rxfh_fields`.
- Dependencies/configuration:
  - Depends heavily on `struct iavf_adapter`, `struct iavf_ring`, virtchnl enums, and queue/vector state from `iavf.h`.
  - Schedules PF/firmware work indirectly through `iavf_schedule_aq_request()` and reset paths via `iavf_reset_step()`.
  - Uses locking primitives expected by the rest of the driver: `rcu_read_lock()`, `spin_lock_bh()`, `netdev_assert_locked()`, `u64_stats_fetch_begin/retry()`.
- Integration role:
  - This is the control-plane bridge from userspace ethtool into VF state and PF virtchnl requests.
  - It coordinates with `iavf_fdir.c` for filter serialization/validation and with `iavf_main.c` for resets, queue sizing, AQ scheduling, and RSS programming.
- Risks:
  - Stat string/value arrays must stay format-compatible; comments note all entries in an array must have identical printf-style argument structure.
  - `iavf_set_rxfh()` copies user-provided indirection entries directly into `adapter->rss_lut`; queue validity is delegated to lower layers or PF behavior.
  - Flow Director user-defined flex parsing only accepts full masks and very limited offset patterns.
  - `iavf_set_itr_per_queue()` rejects changing fixed usecs while adaptive mode is enabled, so user-visible failures can depend on existing per-queue state.
- Study notes:
  - Read this alongside `iavf_fdir.c` for the ethtool Rx classification path.
  - The AQ flags set here (`IAVF_FLAG_AQ_*`) are consumed later by the watchdog/admin queue machinery in `iavf_main.c`.
