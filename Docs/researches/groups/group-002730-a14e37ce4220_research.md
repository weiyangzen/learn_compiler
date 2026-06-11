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

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs.h`
Purpose: declares the public debugfs-facing interface and the small amount of shared debug ABI/state used by `debugfs.c` and `debugfs_htt_stats.c`. It also provides `CONFIG_ATH11K_DEBUGFS` stubs so callers can compile away debugfs support cleanly.

Important symbols/configuration:
- `enum ath11k_dbg_htt_ext_stats_type` is the user-selectable HTT extended-stats namespace; numeric values are sparse and protocol-significant.
- Direct-buffer-ring tracing types: `enum ath11k_dbg_dbr_event`, `struct ath11k_dbg_dbr_entry`, `struct ath11k_dbg_dbr_data`, `struct ath11k_debug_dbr`.
- HTT request container: `struct debug_htt_stats_req` with flexible `buf[]`, completion, selected `type`, target `pdev_id`, and optional `peer_addr`.
- Size limits: `ATH11K_HTT_STATS_BUF_SIZE` is 512 KiB, `ATH11K_FW_STATS_BUF_SIZE` is 1 MiB, `ATH11K_DEBUG_DBR_ENTRIES_MAX` is 512.
- Packet logging enums (`ath11k_pktlog_filter`, `ath11k_pktlog_mode`, `ath11k_pktlog_enum`) and firmware dbglog enums/`struct ath11k_fw_dbglog`.

Dependencies:
- Includes `hal_tx.h`; other referenced types/macros come from the wider ath11k build through transitive headers.
- Public function declarations tie this header to SoC/PDEV lifecycle, firmware-stats processing, per-VIF debugfs population, and DBR entry capture.

Integration role:
- Central contract between the debugfs implementation and the rest of ath11k. Other code can query runtime debug state through helpers like `ath11k_debugfs_is_extd_rx_stats_enabled()`, `ath11k_debugfs_is_pktlog_lite_mode_enabled()`, and `ath11k_debugfs_rx_filter()`.
- The `#ifdef CONFIG_ATH11K_DEBUGFS` split keeps non-debug builds free of conditional call-site clutter.

Risks:
- The enums look ABI-sensitive: changing numeric assignments would break WMI/HTT request semantics or userspace expectations around debugfs values.
- The no-op stubs in the `#else` path mean callers must not rely on side effects from debugfs helpers in non-debug builds.

Study notes:
- This header is the quickest map of what the subsystem exposes: HTT stats types, pktlog modes, DBR capture structures, and dbglog module IDs.
- The inline helpers show which `ar->debug.*` fields are intended to be consumed outside the debugfs files.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/debugfs_htt_stats.c`
Purpose: implements the HTT extended-statistics debugfs path. It lets users select an HTT stats type, sends an HTT host-to-target request, parses the returned TLV stream, formats it into a large text buffer, and exposes that buffer through `debugfs`.

Important symbols/configuration:
- `ath11k_debugfs_htt_ext_stats_handler()` is the receive-side entrypoint. It validates the HTT cookie magic, resolves `pdev_id` to `struct ath11k`, updates `stats_req->done`, parses TLVs with `ath11k_dp_htt_tlv_iter()`, and completes the waiter on final fragments.
- `ath11k_debugfs_htt_stats_req()` builds the cookie, prepares `struct htt_ext_stats_cfg_params`, sends the request via `ath11k_dp_tx_htt_h2t_ext_stats_req()`, and waits up to `3 * HZ`.
- `ath11k_prep_htt_stats_cfg_params()` is the key request-shaping function; it chooses per-type defaults such as “all HWQs”, “all TXQs”, “all command queues”, cumulative CCA mode, or embeds peer MAC bytes into `cfg1..cfg3`.
- Debugfs ABI: `htt_stats_type`, `htt_stats`, and `htt_stats_reset`.
- `ath11k_dbg_htt_ext_stats_parse()` is a large tag-dispatch switch mapping HTT TLV tags to formatter functions.

Dependencies:
- Strong protocol dependency on HTT tag/layout definitions from `debugfs_htt_stats.h` and other ath11k headers.
- Uses datapath helpers (`ath11k_dp_htt_tlv_iter`, `ath11k_dp_tx_htt_h2t_ext_stats_req`), radio lookup (`ath11k_mac_get_ar_by_pdev_id`), and kernel primitives (`completion`, `spin_lock_bh`, `vzalloc/vfree`, `simple_read_from_buffer`).

Integration role:
- This file is the formatting and transport half of the `htt_stats` debugfs feature initialized from `ath11k_debugfs_register()`.
- It enforces a single in-flight HTT stats request per radio through `ar->debug.htt_stats.stats_req`; concurrent opens get `-EAGAIN`.
- It also supports server-side reset of individual HTT stat groups through `htt_stats_reset`.

Risks:
- The parser is large and repetitive; copy/paste mistakes are easy. Two visible examples: `htt_print_peer_ctrl_path_txrx_stats_tlv()` labels both TX and RX sections but prints `peer_rx_mgmt_subtype` in both loops, and `htt_print_tx_sounding_stats_tlv()` appears to print the same four `sounding[]` values for every user iteration.
- Many TLV printers trust that the tag buffer is at least the expected struct size; some variable-length printers clamp with `min_t`, but fixed-layout handlers usually do not validate `len`.
- Output truncation is handled defensively with `scnprintf` and explicit NUL termination, but the code is fundamentally best-effort text formatting into a fixed 512 KiB buffer.
- `ath11k_open_htt_stats()` forbids `PEER_INFO` and `PEER_CTRL_PATH_TXRX_STATS` because no peer-address setup path is visible here; that prevents malformed requests but also means those enum values are not directly usable from this debugfs file alone.

Study notes:
- Read the control flow in this order: `ath11k_debugfs_htt_stats_init()` -> `ath11k_write_htt_stats_type()` -> `ath11k_open_htt_stats()` -> `ath11k_debugfs_htt_stats_req()` -> `ath11k_debugfs_htt_ext_stats_handler()` -> `ath11k_read_htt_stats()`.
- The many `htt_print_*` helpers are mostly mechanical TLV-to-text adapters; the high-value logic is in request preparation, cookie validation, completion handling, and the tag-dispatch table.
- For protocol study, the clearest anchors are the mapping between `enum ath11k_dbg_htt_ext_stats_type`, `ath11k_prep_htt_stats_cfg_params()`, and `ath11k_dbg_htt_ext_stats_parse()`.
