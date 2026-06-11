# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mld-mac.c

Source group: `group-002816-eddc2510bcdf`
Grouped report: `Docs/researches/groups/group-002816-eddc2510bcdf_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mld-mac.c`
- Encapsulates MLD MAC-context programming via `MAC_CONFIG_CMD`: this is the firmware-facing builder/sender layer used by the MLD mac80211 ops.
- `iwl_mvm_mld_mac_ctxt_cmd_common()` fills fields shared across interface types: MAC identity/type, local MLD address, HE/EHT support bits, `nic_not_ack_enabled`, and action. It scans `vif->link_conf[]` under RCU and gates HE/EHT exposure on module params and per-link support.
- Interface-specific builders (`..._cmd_sta`, `..._cmd_ap_go`, `..._cmd_listener`, `..._cmd_ibss`, `..._cmd_p2p_device`) mainly differ in filter flags plus a few role-specific fields such as station association state, CTWindow/OPPPS, TWT policy, and P2P discovery mode.
- `iwl_mvm_mld_mac_ctxt_add()`, `..._changed()`, and `..._remove()` provide the high-level lifecycle. They enforce the `uploaded` state machine and reuse `iwl_mvm_mld_mac_ctx_send()` to dispatch the right per-iftype command shape.
- Dependencies are limited but important: firmware command versioning for `MAC_CONFIG_CMD`, shared helpers like `iwl_mvm_is_nic_ack_enabled()`, `iwl_mvm_get_mac_type()`, `iwl_mvm_mac_ctxt_cmd_ap_set_filter_flags()`, and vif/link state prepared elsewhere.
- Risks and study notes: command layout depends on version (`cmd_ver` 1..3), and EHT is only advertised if HE is also enabled on a link. This file is best read alongside `mld-mac80211.c`, because the latter decides when `ADD` vs `MODIFY` is issued and what surrounding state must already exist.
