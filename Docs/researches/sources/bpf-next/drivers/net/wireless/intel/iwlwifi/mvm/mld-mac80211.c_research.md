# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mld-mac80211.c

Source group: `group-002816-eddc2510bcdf`
Grouped report: `Docs/researches/groups/group-002816-eddc2510bcdf_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mld-mac80211.c`
- Provides the MLD-specific `ieee80211_ops` table (`iwl_mvm_mld_hw_ops`) and the higher-level mac80211 callbacks that differ from legacy operation: interface add/remove, per-link BSS changes, vif config changes, AP/IBSS lifecycle, chanctx assignment, and ROC.
- `iwl_mvm_mld_mac_add_interface()` / `...remove_interface()` are the MLD counterparts to legacy interface setup/teardown. They allocate MAC context resources, push `MAC_CONFIG_CMD`, create/remove the default link, manage beacon-filter eligibility, P2P-device bookkeeping, monitor-mode flags, MEI hooks, and debugfs exposure.
- MLD state propagation is split between `iwl_mvm_mld_link_info_changed*()` and `iwl_mvm_mld_vif_cfg_changed*()`: link-local changes update firmware link context and TX power constraints, while vif-wide changes handle association transitions, periodic statistics, session protection, SMPS/power updates, and shared post-association logic.
- Channel-context operations are per-link rather than deflink-only: `__iwl_mvm_mld_assign_vif_chanctx()` attaches a PHY context, pushes link activation/rates info, and adds monitor sniffer state; unassign deactivates the link and, for non-associated cases, removes/re-adds the link to clean firmware state.
- AP/IBSS start/stop (`iwl_mvm_mld_start_ap_ibss()`, `...stop_ap_ibss()`) are slimmer than legacy because MLD link activation already happened during chanctx assignment; they focus on beacon template programming, broadcast/multicast internal stations, responder state, and shared common AP bookkeeping.
- Risks and study notes: MLD splits logic between vif-level and link-level callbacks, so ordering matters. Watch the reliance on `link[0] == deflink`, the “remove/re-add link” cleanup hack in unassign, and the separate MLD ops table selecting shared helpers from `mac80211.c` versus MLD-specific implementations here.
