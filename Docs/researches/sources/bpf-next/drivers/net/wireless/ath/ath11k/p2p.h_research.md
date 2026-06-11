# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/p2p.h

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/p2p.h`
- Purpose: declares the P2P NOA update interface and the tiny iterator argument struct used for vdev-targeted updates.
- Important symbols: `struct ath11k_p2p_noa_arg`, `ath11k_p2p_noa_update()`, `ath11k_p2p_noa_update_by_vdev_id()`.
- Dependencies: local `wmi.h` plus forward use of ath11k vif/core types from included headers elsewhere.
- Integration role: header boundary between firmware event handling and P2P IE caching logic in `p2p.c`.
- Risks/study notes: very thin API; correctness depends on callers supplying a valid `ath11k_wmi_p2p_noa_info` lifetime during update.
