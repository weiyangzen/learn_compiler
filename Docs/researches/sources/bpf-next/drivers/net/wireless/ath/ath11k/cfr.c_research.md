# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/cfr.c

Source group: `group-002729-2ac2fc84fba6`
Grouped report: `Docs/researches/groups/group-002729-2ac2fc84fba6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/cfr.c`
- Purpose: CFR capture feature implementation: direct-buffer ring setup, WMI TX-event and DBR-event correlation, relayfs export, per-peer/unassociated-peer control, and debugfs knobs.
- Important symbols/config: `ath11k_cfr_correlate_and_relay()` is the core state machine joining DBR and TX events by PPDU ID; `ath11k_cfr_process_data()` parses DMA headers and holds/releases DBR buffers; `ath11k_process_cfr_capture_event()` matches WMI correlation info back to LUT entries by DMA address; `ath11k_cfr_send_peer_cfr_capture_cmd()` translates user config to firmware enums and tracks peer-count limits.
- Dependencies: Relayfs/debugfs, WMI, direct-buffer ring APIs, RCU for vdev->radio lookup, SKB-like ring buffers, and `ab->hw_params.cfr_*` sizing knobs from `core.c`.
- Integration role: Optional feature gated by firmware service bits and hardware params. `core.c` calls `ath11k_cfr_init/deinit`; DBR events come through `dbring.c`; peer configuration is exposed through debugfs and per-peer state in `struct ath11k_sta`.
- Risks: Correlation is stateful and timing-sensitive; stale held DBR buffers are reclaimed only by heuristics in `ath11k_cfr_free_pending_dbr_events()`. LUT matching for TX events is by DMA address scan, O(n) over LUT size. Debugfs parsing for unassociated peers is permissive and operationally easy to misuse.
- Study notes: Understand three data structures together: LUT entry, CFR header metadata, and DBR ring element. The release path differs depending on whether DBR or TX event arrives first.
