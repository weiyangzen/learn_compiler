# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/dfs.c

Source group: `group-002760-48fa040f2bcd`
Grouped report: `Docs/researches/groups/group-002760-48fa040f2bcd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/dfs.c`
Implements DFS radar PHY-error postprocessing and chirp detection before feeding pulses into the generic DFS pattern detector. Important pieces are `ath9k_dfs_process_phyerr`, `ath9k_postprocess_radar_event`, `ath9k_check_chirping`, and helpers decoding FFT-derived max-bin gradients; pulse bandwidth flags distinguish primary/extension/DC detections. It depends on RX descriptor fields, current channel width/clock mode, `dfs_pattern_detector` callbacks, and debug/stat macros; its integration role is to translate raw radar PHY errors into `pulse_event`s and invoke `ieee80211_radar_detected` when patterns match. Risks are false positives/negatives from heuristic chirp checks, dependence on exact payload trailer layout, and bandwidth/RSSI filtering thresholds that are hardware- and environment-sensitive.
