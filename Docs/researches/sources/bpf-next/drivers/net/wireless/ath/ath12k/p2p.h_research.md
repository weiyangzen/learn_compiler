# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/p2p.h

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/p2p.h`
- Purpose: header for the minimal P2P NOA update API.
- Important symbols/config: `struct ath12k_p2p_noa_arg` bundles `(vdev_id, ar, noa)` for interface iteration; exports `ath12k_p2p_noa_update()` and `_by_vdev_id()`.
- Dependencies/integration/risk notes: depends on `wmi.h` and forward declarations from broader ath12k headers. This file is intentionally narrow; the notable study point is that P2P state propagation is keyed by firmware `vdev_id`, not by mac80211 vif pointer alone.
