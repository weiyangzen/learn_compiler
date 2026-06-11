# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mlo.c

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mlo.c`
- Purpose: implements EMLSR/MLO policy for Intel `iwlwifi` MLD stations: block/unblock state, forced exits, retry/selection logic, throughput/channel-load/BT/NAN/non-BSS gating, and firmware notification handling.
- Important symbols/configuration: `HANDLE_EMLSR_BLOCKED_REASONS`/`HANDLE_EMLSR_EXIT_REASONS` keep enum-to-string/debug output in sync; timeouts such as `IWL_MLD_PREVENT_EMLSR_TIMEOUT`, `IWL_MLD_EMLSR_PREVENT_SHORT/LONG`, `IWL_MLD_EMLSR_BLOCKED_TMP_NON_BSS_TIMEOUT`; thresholds such as `EMLSR_SEC_LINK_MIN_PERC`, `EMLSR_MIN_TX/RX`, `SCALE_FACTOR` for grading.
- Core control flow: `_iwl_mld_exit_emlsr()` collapses active links to one link via `ieee80211_set_active_links{,_async}()` and records prevention state; `_iwl_mld_emlsr_block()` and `iwl_mld_unblock_emlsr()` manipulate `mld_vif->emlsr.blocked_reasons`; `iwl_mld_retry_emlsr()` restarts internal MLO scan when conditions improve.
- Link selection: `_iwl_mld_select_links()` builds `iwl_mld_link_sel_data`, grades links via `iwl_mld_get_link_grade()`, rejects invalid EMLSR pairs with `iwl_mld_emlsr_pair_state()`, and prefers 2-link EMLSR combinations when their computed grade beats single-link operation.
- Dependencies/integration: tightly coupled to mac80211 (`ieee80211_iterate_active_interfaces_mtx`, link-conf dereferences, connection loss/cfg changes), PHY state (`avg_channel_load_not_by_us` from `phy.c`), firmware ESR notifications, and driver-private `iwl_mld_vif/link/sta` state.
- Risks/study notes: many decisions depend on asynchronous delayed work and bitmask state; repeated exits extend prevention windows, so race analysis around `blocked_reasons` and link activation is important. `reason & IWL_MLD_PREVENT_EMLSR_REASONS` assumes enum values are bitmasks. Channel-load data is explicitly invalid while in EMLSR and must be reset on exit.
