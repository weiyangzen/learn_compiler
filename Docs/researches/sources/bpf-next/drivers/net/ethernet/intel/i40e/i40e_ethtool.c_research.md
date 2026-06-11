# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_ethtool.c

Source group: `group-002488-2f0142133a45`
Grouped report: `Docs/researches/groups/group-002488-2f0142133a45_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_ethtool.c`

This is the i40e driver’s `ethtool_ops` implementation. It exposes runtime diagnostics, link configuration, EEPROM/module access, queue/ring tuning, RSS and Flow Director programming, pause/FEC/EEE/WoL settings, private flags, and statistics export for PF/VSI objects.

Important symbols and configuration:
- Statistics framework: `struct i40e_stats`, `I40E_STAT`, `i40e_add_one_ethtool_stat`, `i40e_add_queue_stats`, `i40e_add_stat_strings`, plus the static descriptor arrays such as `i40e_gstrings_net_stats`, `i40e_gstrings_stats`, `i40e_gstrings_pfc_stats`.
- Static sizing invariants: `I40E_*_STATS_LEN`, `i40e_get_stats_count`, and the paired `WARN_ONCE` checks in `i40e_get_ethtool_stats`/`i40e_get_stat_strings`. The file explicitly relies on ethtool stat counts never changing for a given netdev instance.
- Link settings: `i40e_phy_type_to_ethtool`, `i40e_get_settings_link_up`, `i40e_get_link_ksettings`, `i40e_set_link_ksettings`, `i40e_speed_to_link_speed`. These translate firmware PHY/link capability bitfields into ethtool link modes and back.
- Flow control/FEC/EEE: `i40e_get_pauseparam`/`set_pauseparam`, `i40e_get_fec_param`/`set_fec_param`, `i40e_get_eee`/`set_eee`.
- Queue tuning: `i40e_get_ringparam`/`set_ringparam`, `__i40e_get_coalesce`, `__i40e_set_coalesce`, `i40e_set_itr_per_queue`.
- RSS and Rx classification: `i40e_get_rxfh`, `i40e_set_rxfh`, `i40e_get_rxfh_fields`, `i40e_set_rxfh_fields`, `i40e_get_rxnfc`, `i40e_set_rxnfc`.
- Flow Director internals: flexible user data parsing (`i40e_parse_rx_flow_user_data`), global input-set management (`i40e_check_fdir_input_set`), PIT bookkeeping (`i40e_find_flex_offset`, `i40e_reprogram_flex_pit`), and filter list maintenance (`i40e_update_ethtool_fdir_entry`, `i40e_add_fdir_ethtool`).
- Final integration surface: `i40e_ethtool_ops`, `i40e_ethtool_recovery_mode_ops`, `i40e_set_ethtool_ops`.

Dependencies and integration role:
- Depends heavily on the driver’s admin queue and hardware abstractions: `i40e_aq_get_phy_capabilities`, `i40e_aq_set_phy_config`, `i40e_update_link_info`, `i40e_set_fc`, `i40e_add_del_fdir`, `i40e_config_rss`, register accessors, and many `pf/vsi/ring` fields.
- Integrates user-space `ethtool` requests with firmware/HW state transitions; it is the policy-heavy boundary where kernel API semantics are mapped onto i40e device capabilities and limitations.

Risks and study notes:
- Several operations are global or PF-scoped, not per-netdev: RSS hash input sets, flexible PIT programming, many private flags, and some link/FEC settings. The code guards this with PF0/MFP/partition checks.
- Flow Director stores reversed src/dst fields relative to user-facing Rx filter semantics; this is intentional but easy to misread.
- The file uses `__I40E_CONFIG_BUSY` spin/retry locking around disruptive link/ring changes; failures can leave the operation rejected rather than partially applied.
- `i40e_speed_to_link_speed()` maps `SPEED_5000` using `ETHTOOL_LINK_MODE_2500baseT_Full_BIT`, which is worth verifying during study because it looks inconsistent with the surrounding LUT.
- Stats/reporting correctness depends on keeping string arrays, length macros, and data copy order perfectly aligned.
