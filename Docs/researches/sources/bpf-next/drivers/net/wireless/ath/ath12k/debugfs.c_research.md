# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs.c

Source group: `group-002738-15c2b21ce464`
Grouped report: `Docs/researches/groups/group-002738-15c2b21ce464_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/debugfs.c`
- Purpose: debugfs control/inspection endpoints for firmware crash simulation, radar simulation, TPC stats, extended RX stats, link stats, device DP stats, and firmware stats.
- Important symbols/config:
  - Control files:
    - `simulate_fw_crash`: supports `assert` by sending `ath12k_wmi_force_fw_hang_cmd()`.
    - `dfs_simulate_radar`: calls `ath12k_wmi_simulate_radar()`.
    - `ext_rx_stats`: toggles monitor TLV filter programming via `ath12k_dp_tx_htt_rx_filter_setup()`.
    - `tpc_stats_type`: selects `enum wmi_halphy_ctrl_path_stats_id`.
  - Readout paths:
    - TPC: `ath12k_open_tpc_stats()`, `ath12k_tpc_stats_fill()/print()/fill_pream()/get_rate()`.
    - Link stats: `ath12k_open_link_stats()`.
    - Device DP stats: `ath12k_debugfs_dump_device_dp_stats()`.
    - FW stats: `vdev_stats`, `beacon_stats`, `pdev_stats`.
  - Registration: `ath12k_debugfs_soc_create/destroy()`, `ath12k_debugfs_register/unregister()`, `ath12k_debugfs_pdev_create()`, `ath12k_debugfs_op_vif_add()`.
- Dependencies:
  - Heavy coupling to WMI/DP/mac80211/wiphy locking/debugfs and numerous rate/TPC constants from `debugfs.h`.
  - Uses `ath12k_fw_stats_*` helpers from `core.c`.
- Integration role:
  - Provides operator/developer observability and fault injection around running radios and SOC-wide state.
  - Bridges per-radio (`ar`) and per-device (`ab`) diagnostics into debugfs hierarchy.
- Risks:
  - Several debugfs open paths allocate large temporary buffers and synchronously wait for firmware responses.
  - TPC/rate formatting logic is complex and table-driven; easy place for indexing mistakes during future feature expansion.
  - `ext_rx_stats` mutates monitor-ring filters live and depends on hardware state/rxdma configuration.
- Study notes:
  - The TPC path is the densest logic here; it converts firmware tables into human-readable power matrices by preamble/NSS/chain.
  - Registration layout distinguishes SOC-level debugfs (`ab->debugfs_soc`) from per-radio directories.
