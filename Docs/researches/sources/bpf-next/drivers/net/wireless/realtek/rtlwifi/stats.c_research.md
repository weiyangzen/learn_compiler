# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/stats.c

Source group: `group-002879-983bcba12ef4`
Grouped report: `Docs/researches/groups/group-002879-983bcba12ef4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/stats.c`
Implements reusable signal-strength and PHY-stat smoothing for rtlwifi. `rtl_query_rxpwrpercentage()` maps dBm-like power into a 0–100 percentage, `rtl_evm_db_to_percentage()` converts EVM dB to percent, `rtl_signal_scale_mapping()` reshapes percentage into UI-friendly strength, and `rtl_process_phyinfo()` updates RSSI/PWDB/link-quality tracking through helper functions with sliding windows and per-station smoothing. Dependencies are `rtl_priv`, `rtl_stats`, rtlwifi station lookup, and the RF-path constants used for per-chain stats. Integration role is post-processing: RX code such as `rtl8821ae/trx.c` feeds raw PHY measurements here so rtlwifi can maintain long-lived signal metrics for roaming, rate control, and UI reporting. Risks: the code intentionally only updates on `packet_matchbssid`, so off-BSS frames are ignored for rolling stats, and the dBm conversion path is approximate (`rtl_translate_todbm()` derives from the UI scale, not raw hardware power). Study note: the smoothing behavior differs for rising vs falling values, so transient improvements decay differently than regressions.
