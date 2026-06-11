# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/ce.c

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/ce.c`
- Purpose: static Copy Engine topology tables for Wi-Fi 7 targets and host-side CE handling parameters.
- Important symbols/config: per-chip arrays for QCN9274, WCN7850, and IPQ5332:
  - target CE layouts: `ath12k_wifi7_target_ce_config_wlan_*`
  - service-to-pipe maps: `ath12k_wifi7_target_service_to_ce_map_wlan_*`
  - host CE attributes: `ath12k_wifi7_host_ce_config_*`
- Dependencies: CE core structs/macros, HTC service IDs, datapath receive callbacks like `ath12k_htc_rx_completion_handler` and `ath12k_dp_htt_htc_t2h_msg_handler`.
- Integration role: firmware bring-up consumes these tables to agree on host/target transport routing for WMI, HTT, pktlog, diag logging, and auxiliary copy engines.
- Risks: these tables are effectively ABI with firmware. Any wrong pipe number, direction, ring depth, or callback assignment will break transport subtly. Comments show several “reserved” slots and “Additions here” markers, so extending the mapping must preserve terminators and firmware expectations.
- Study notes: differences between chips are meaningful: WCN7850 has host-only CE7/IPA-related CE8 and no explicit diag/pktlog receive callback setup like QCN9274/IPQ5332.
