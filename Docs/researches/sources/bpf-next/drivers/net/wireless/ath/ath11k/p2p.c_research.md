# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/p2p.c

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/p2p.c`
- Purpose: builds and installs P2P Notice of Absence vendor IE data from firmware-provided `ath11k_wmi_p2p_noa_info`.
- Important symbols: `ath11k_p2p_noa_ie_fill()` serializes the Wi-Fi Alliance P2P IE; `ath11k_p2p_noa_ie_len_compute()` suppresses empty NOA/OPPPS state; `ath11k_p2p_noa_update_by_vdev_id()` finds the right vif via `ieee80211_iterate_active_interfaces_atomic`.
- Dependencies: `wmi.h` bitfield definitions, `mac.h`/core vif types, mac80211 P2P structures (`struct ieee80211_p2p_noa_attr`), spinlock-protected `ar->data_lock`.
- Integration role: firmware NOA updates are translated into cached per-vif beacon/probe-response IE payload (`arvif->u.ap.noa_data` / `noa_len`) for AP/P2P GO operation.
- Risks/study notes: memory ownership is explicit and lock-protected; updates free/replace cached IE atomically under `data_lock`. The code only touches the targeted `vdev_id`, so cross-vif leakage is avoided if IDs are correct.
