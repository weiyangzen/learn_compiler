# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ap.c

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ap.c`
Handles AP/IBSS startup helpers: beacon template creation/update, TIM/TWT/CSA/ECSA offset derivation, beacon rate flag selection, and delayed installation of “early” AP keys once FW multicast/broadcast stations exist. Important entry points are `iwl_mld_update_beacon_template()`, `iwl_mld_start_ap_ibss()`, `iwl_mld_stop_ap_ibss()`, and the early-key helpers.

It integrates mac80211 beacon generation with firmware `BEACON_TEMPLATE_CMD`, link context updates, multicast/broadcast STA setup, P2P context tweaks, and low-latency policy. Risks/study notes: several assumptions are explicit (`IWL_MLD_NON_TRANSMITTING_AP` false, active link already configured, FILS heuristic based on PSC/6 GHz width), and the TIM/IE offset search is byte-walk logic that depends on well-formed beacon IEs.
