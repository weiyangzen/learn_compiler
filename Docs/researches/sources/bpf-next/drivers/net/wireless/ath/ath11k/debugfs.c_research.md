# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs.c

Source group: `group-002730-a14e37ce4220`
Grouped report: `Docs/researches/groups/group-002730-a14e37ce4220_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs.c`
Purpose: implements most ath11k debugfs endpoints. It exposes firmware stats, SOC datapath stats, SRAM dumps, firmware crash simulation, pktlog and RX/TX extended-stat toggles, direct-buffer-ring tracing, peer power-save controls, and TWT test hooks. It also creates/removes per-SoC, per-PDEV, and per-VIF debugfs directories.

Important symbols/configuration:
- `ath11k_debugfs_soc_create()`, `ath11k_debugfs_pdev_create()`, `ath11k_debugfs_register()` build the directory/file layout.
- `fops_*` tables define the debugfs ABI; notable files are `simulate_fw_crash`, `soc_dp_stats`, `sram`, `fw_stats/*`, `ext_tx_stats`, `ext_rx_stats`, `pktlog_filter`, `fw_dbglog_config`, `enable_dbr_debug`, `ps_state_enable`, `ps_timekeeper_enable`, `reset_ps_duration`, and per-VIF `twt/*`.
- `ath11k_debugfs_fw_stats_process()` is the only visible firmware-stats completion helper here; beacon stats are special because requests are issued once per active VDEV.
- `ath11k_debugfs_add_dbring_entry()` records SRNG head/tail snapshots into a circular debug buffer keyed by `enum wmi_direct_buffer_module`.
- Ring-name tables `htt_bp_umac_ring[]` and `htt_bp_lmac_ring[]` back human-readable backpressure dumps.

Dependencies:
- Heavy coupling to WMI/DP/HAL helpers: `ath11k_mac_fw_stats_request()`, `ath11k_wmi_fw_stats_fill()`, `ath11k_dp_tx_htt_rx_filter_setup()`, `ath11k_wmi_force_fw_hang_cmd()`, `ath11k_hif_read()`, TWT WMI helpers, and monitor/filter defaults from other ath11k units.
- Linux kernel synchronization and I/O primitives: `debugfs_*`, `mutex_lock`, `spin_lock_bh`, `completion`, `vmalloc/vfree`, `simple_read_from_buffer`, `simple_write_to_buffer`.

Integration role:
- This is the user-facing control plane for ath11k diagnostics. It bridges debugfs writes into firmware commands, datapath ring reconfiguration, workqueue reset scheduling, and per-station bookkeeping.
- It also seeds the HTT stats subsystem by calling `ath11k_debugfs_htt_stats_init(ar)` during PDEV registration.

Risks:
- Several knobs are intentionally disruptive: `simulate_fw_crash`, `dfs_simulate_radar`, TWT dialog writes, and peer power-save toggles can perturb live radios.
- Memory usage is nontrivial: firmware stats opens allocate `ATH11K_FW_STATS_BUF_SIZE` per reader; DBR tracing allocates `ATH11K_DEBUG_DBR_ENTRIES_MAX` entries.
- Some writes only change driver state locally in this file (`extd_tx_stats`, parts of power-save tracking), so their real effect depends on other call sites consuming those fields.
- `ath11k_debugfs_dbr_dbg_init()` has a visible partial-initialization risk: if entry allocation fails after the directory/object is created, cleanup is not done in the failing path.
- A few interfaces ignore most input content and treat “any write” as the trigger (`dfs_simulate_radar`, `reset_ps_duration` after successful byte parse), which is convenient but easy to misuse.

Study notes:
- Follow the open/read/release triplets for `pdev_stats`, `vdev_stats`, and `beacon_stats`; they show the standard “request FW stats, format into temp buffer, expose via debugfs” pattern.
- `pktlog_filter` and `ext_rx_stats` are the best places to study monitor-status ring filter programming.
- TWT debugfs is added only for AP VIFs, or STA VIFs when `WMI_TLV_SERVICE_STA_TWT` is advertised.
