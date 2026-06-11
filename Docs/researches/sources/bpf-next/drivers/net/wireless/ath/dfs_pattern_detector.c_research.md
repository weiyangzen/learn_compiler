# Research: sources/bpf-next/drivers/net/wireless/ath/dfs_pattern_detector.c

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/dfs_pattern_detector.c`
- Purpose: DFS radar pattern detector orchestrator. It maps regulatory region to radar specs, maintains per-channel detector sets, and reports radar detections from pulse streams.
- Important symbols: `struct radar_types`, `dfs_domains[]`, `channel_detector_*()`, `dpd_add_pulse()`, `dpd_set_domain()`, `dfs_pattern_detector_init()`.
- Dependencies/config: `dfs_pattern_detector.h`, `dfs_pri_detector.h`, `ath_dbg()`, and `CONFIG_CFG80211_CERTIFICATION_ONUS` gating.
- Integration role: High-level DFS engine above PRI detectors. Consumers feed `struct pulse_event`; the detector fans out to region-specific per-channel `pri_detector` instances.
- Risks: Unsupported/unset DFS region is fail-safe and treated as radar detected. Channel detectors are dynamically allocated per frequency and reset on timestamp wraparound. Region change destroys detector state.
- Study notes: Radar specs are baked in for ETSI/FCC/JP using macros that precompute tolerances and thresholds. Detection returns optional matched `radar_detector_specs` to callers.
