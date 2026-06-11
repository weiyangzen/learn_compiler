# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rs-fw.c

Source group: `group-002818-4c8cb830363c`
Grouped report: `Docs/researches/groups/group-002818-4c8cb830363c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rs-fw.c`
- Purpose: firmware-offload side of rate scaling/TLC configuration. It translates mac80211 STA/link capabilities into `iwl_tlc_config_cmd_v4/v3`, handles FW TLC update notifications, and initializes per-link FW RS state.
- Important symbols: `rs_fw_get_config_flags()` derives LDPC/STBC/DCM/EHT-LTF flags; `rs_fw_*_set_enabled_rates()` builds per-NSS/per-bandwidth masks for VHT/HE/EHT; `rs_fw_get_max_amsdu_len()` computes negotiated MPDU/AMSDU limits; `iwl_mvm_rs_fw_rate_init()` sends the TLC config command; `iwl_mvm_tlc_update_notif()` consumes FW-selected rate/AMSDU updates.
- Dependencies: strong coupling to mac80211 capability structs (`ieee80211_link_sta`, HE/EHT/VHT caps), FW command/layout types from `fw-api.h`, and MVM station/link lookup state (`fw_id_to_link_sta`, `fw_id_to_mac_id`, `iwl_mvm_link_sta`).
- Integration role: this is the offload path selected by `iwl_mvm_rs_rate_init()` in `rs.c` when TLC offload is available. It also feeds aggregation state back into mac80211 via `link_sta->agg.*` and `ieee80211_sta_recalc_aggregates()`.
- Risks: capability intersection logic is subtle and version-sensitive; command version fallback (`v4` vs `v3`/<`3`) is easy to regress; AMSDU update handling relies on RCU lookups and debugfs-related `orig_amsdu_len` checks; EHT 20 MHz handling synthesizes data from 80 MHz fields in some cases, which is worth validating when studying EHT behavior.
- Study notes: offload mode mostly computes allowlists and limits, then firmware owns ongoing rate decisions; compare this file with `rs.c` to separate “policy encoded in host” from “policy delegated to FW”.
