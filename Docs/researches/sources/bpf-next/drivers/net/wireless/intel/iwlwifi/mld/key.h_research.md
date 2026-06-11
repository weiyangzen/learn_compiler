# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/key.h

Source group: `group-002811-2a0d593c5cb4`
Grouped report: `Docs/researches/groups/group-002811-2a0d593c5cb4_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/key.h`
Public key-management header exposing add/remove/update helpers plus a restart cleanup iterator that simply invalidates `hw_key_idx`. Integration role is mostly contractual: callers in mac80211/STA/AP flows rely on these APIs to mirror mac80211 key state into firmware and to query beacon-protection status via `iwl_mld_beacon_protection_enabled()`. Study note: the header shows the module boundary cleanly; most complexity lives in `key.c`.
