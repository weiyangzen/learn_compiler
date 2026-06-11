# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/p2p.c

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/p2p.c`
- Purpose: builds and updates P2P Notice of Absence information elements stored on AP/P2P vifs, using firmware-provided WMI NOA data.
- Important symbols/config: `ath12k_p2p_noa_ie_fill()`, `_len_compute()`, `_assign()`, `__ath12k_p2p_noa_update()`, and `ath12k_p2p_noa_update_by_vdev_id()`; the code formats a vendor IE plus `ieee80211_p2p_noa_attr`/descriptor array.
- Dependencies/integration/risk notes: depends on `mac80211`, `core.h`, `mac.h`, `p2p.h`, and WMI bitfield helpers/types. Concurrency is explicit: `ar->data_lock` protects `ahvif->u.ap.noa_data/noa_len`, RCU is used while iterating active interfaces, and allocations use `GFP_ATOMIC`; risks are stale `deflink` assumptions for MLO-capable vif structures, descriptor count trust from firmware, and lost updates on allocation failure.
