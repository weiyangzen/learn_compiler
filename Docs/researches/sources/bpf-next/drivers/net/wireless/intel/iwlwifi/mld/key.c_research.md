# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/key.c

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/key.c`
Handles firmware key install/remove/update and tracking of special management keys. Core logic computes firmware key flags and STA masks from mac80211 inputs (`iwl_mld_get_key_flags()`, `iwl_mld_get_key_sta_mask()`), programs `SEC_KEY_CMD`, tracks the single FW-resident IGTK per link, BIGTK pointers, and updates STA masks when link-station membership changes. Risks are nuanced AP-vs-STA and per-link-vs-global semantics, key-slot assumptions (`keyidx` 4/5 for IGTK, 6/7 for BIGTK), and restart/resume behavior under `CONFIG_PM_SLEEP` where FW may already own or have dropped keys.
