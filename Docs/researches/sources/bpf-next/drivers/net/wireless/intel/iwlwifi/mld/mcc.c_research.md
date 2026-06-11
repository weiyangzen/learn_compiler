# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mcc.c

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/mcc.c`
Implements regulatory/MCC synchronization with firmware and cfg80211. It sends `MCC_UPDATE_CMD`, copies and validates variable-length `iwl_mcc_update_resp_v8`, parses the returned channel table into a regdomain via `iwl_parse_nvm_mcc_info()`, tracks source IDs, replays last MCC on startup, and handles async chub MCC updates while avoiding Wi-Fi-sourced changes during association. Dependencies include NVM/regulatory parsing, FW notification versioning, BIOS MCC fallback, and puncturing policy; risks are response-size/version coupling and the subtle distinction between “current MCC fetch”, “apply last MCC”, and “cfg80211 update only if changed”.
