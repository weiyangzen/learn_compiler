# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/scan.c

Source group: `group-002803-5f802870e3bc`
Grouped report: `Docs/researches/groups/group-002803-5f802870e3bc_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/scan.c`
- Purpose: firmware scan orchestration for normal mac80211 scans and internal short passive scans used as RF reset/re-tune recovery.
- Important symbols/configuration: dwell constants (`IWL_ACTIVE_DWELL_*`, `IWL_PASSIVE_DWELL_*`), `iwl_scan_initiate()`, `iwlagn_request_scan()`, `iwl_send_scan_abort()`, `iwl_process_scan_complete()`, `iwl_fill_probe_req()`, and deferred workers for scan watchdog, abort, completion, and internal-scan start.
- Dependencies: uses `priv->scan_request` from mac80211, RX scan notifications dispatched from `rx.c`, PAN parameter updates from `rxon.c`, antenna selection helpers, BT coexistence flags, and firmware scan command/layout definitions.
- Integration role: owns scan state bits and command construction. It coordinates firmware scan start/abort/completion, restores post-scan RXON/power/TX-power state via `iwlagn_post_scan()`, and exposes `iwl_internal_short_hw_scan()` for recovery code.
- Risks: scan state is spread across `STATUS_SCANNING`, `STATUS_SCAN_HW`, `STATUS_SCAN_COMPLETE`, and `STATUS_SCAN_ABORTING`; races are explicitly handled and easy to regress. Probe-template sizing depends on `max_probe_length` and channel count limits. Internal scans can defer or restart pending external scans.
- Study notes: read the completion path together: notification handler sets bits and queues work, `iwl_process_scan_complete()` finalizes state, then `iwlagn_post_scan()` replays deferred RXON/power changes. The dwell-time limiter is important when associated on one or two contexts.
