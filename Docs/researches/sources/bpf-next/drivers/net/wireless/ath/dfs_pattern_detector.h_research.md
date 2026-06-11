# Research: sources/bpf-next/drivers/net/wireless/ath/dfs_pattern_detector.h

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/dfs_pattern_detector.h`
- Purpose: Public interface and data model for DFS pattern detection.
- Important symbols: `PRI_TOLERANCE`, `struct ath_dfs_pool_stats`, `struct pulse_event`, `struct radar_detector_specs`, `struct dfs_pattern_detector`, `dfs_pattern_detector_init()`.
- Dependencies/config: Linux types/list/nl80211, forward dependency on `struct ath_common`.
- Integration role: ABI between ATH drivers and DFS detector implementation.
- Risks: Structure fields like `radar_spec` and `channel_detectors` are implementation-sensitive despite being visible; callers should treat method pointers as the API surface.
- Study notes: `pulse_event` is the minimal hardware-to-detector input: timestamp, frequency, width, RSSI, chirp.
