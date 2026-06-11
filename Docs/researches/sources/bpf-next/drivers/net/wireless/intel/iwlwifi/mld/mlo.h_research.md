# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mlo.h

Source group: `group-002812-1184ddbc707f`
Grouped report: `Docs/researches/groups/group-002812-1184ddbc707f_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mlo.h`
- Purpose: public MLO/EMLSR header exposing policy entry points and small inline helpers used across the MLD subsystem.
- Important helpers: `iwl_mld_emlsr_active()` uses `IEEE80211_VIF_EML_ACTIVE` as the active-state proxy; `iwl_mld_vif_has_emlsr_cap()` gates EMLSR on authorization, station+MLD mode, firmware-advertised capability, and non-CDB hardware.
- Link helpers: `iwl_mld_max_active_links()` selects firmware limits by interface type; `iwl_mld_count_active_links()` counts active chanctx attachments; `iwl_mld_get_primary_link()` resolves primary link, preferring `mld_vif->emlsr.primary` while active; `iwl_mld_get_other_link()` assumes at most two active links.
- Exported integration points: block/unblock/exit APIs, notification handlers, throughput/BT/channel-load checks, NAN/non-BSS block checks, temporary non-BSS blocking, and TPT ignore toggles.
- Test surface: `iwl_mld_emlsr_pair_state()` is exposed only when `CONFIG_IWLWIFI_KUNIT_TESTS` is enabled, marking pair validation as an intended unit-test seam.
- Risks/study notes: several inlines require the wiphy lock (`lockdep_assert_wiphy`) and assume valid `vif->active_links`; callers must respect those invariants.
