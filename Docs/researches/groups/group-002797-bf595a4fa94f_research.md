## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/4965-debug.c`

**Purpose.** Debugfs-facing statistics dumper for the 4965 iwlegacy driver. It formats the firmware/uCode statistics snapshots already stored in `il->_4965.{stats,accum_stats,delta_stats,max_delta}` into text for userspace reads.

**Important symbols/configuration.**
- `fmt_value`, `fmt_table`, `fmt_header`: fixed layout strings for one-value vs current/cumulative/delta/max tables.
- `il4965_stats_flag()`: decodes `il->_4965.stats.flag`, including clear-state, band (`2.4 GHz` vs `5.2 GHz`), and narrow-band mode.
- `il4965_ucode_rx_stats_read()`: emits RX counters across OFDM, CCK, GENERAL, and OFDM_HT groups.
- `il4965_ucode_tx_stats_read()`: emits TX counters, including aggregate/BA-related retry-scheduler stats.
- `il4965_ucode_general_stats_read()`: emits temperature/timestamp plus general debug/diversity/runtime counters.
- `il4965_debugfs_ops`: wires these readers into the driver’s debugfs ops table.

**Dependencies.**
- Internal driver state from `struct il_priv` and nested `il->_4965` stats layouts defined in `common.h` / `4965.h`.
- Kernel helpers: `scnprintf`, `kzalloc`, `kfree`, `simple_read_from_buffer`, `le32_to_cpu`, `il_is_alive()`.
- Exposed only when the surrounding driver registers `il4965_debugfs_ops` under debugfs-capable builds.

**Integration role.** Read-only observability layer over stats maintained elsewhere in the RX path (`N_STATS`/`C_STATS` handling in the MAC file). It does not collect or update counters; it only snapshots already-computed values for diagnostics.

**Risks.**
- Buffer sizing is heuristic (`sizeof(struct ...)*N + constant`), so future struct growth could silently truncate output; `scnprintf` prevents overflow but not omission.
- Mixed endian handling is intentional but asymmetric: “current” values are `le32_to_cpu(...)`, while cumulative/delta/max are assumed host-endian because they were preprocessed earlier.
- Output can be stale relative to live firmware activity; the file itself documents that it reports the last stats notification, not real-time state.

**Study notes.**
- Useful entry point for understanding what stats the firmware reports and how the driver groups them.
- The four-column pattern maps directly to per-notification (`current`), running sum (`cumulative`), per-interval (`delta`), and peak interval (`max`) maintenance in the main driver.

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/4965-mac.c`

**Purpose.** Main hardware-specific 4965 MAC/PCI driver implementation. It covers device bring-up/teardown, firmware loading, RX/TX DMA queues, interrupt handling, mac80211 callbacks, aggregation, crypto key programming, scanning, beaconing, and runtime calibration orchestration.

**Important symbols/configuration.**
- Module identity/config: `DRV_NAME`, `DRV_DESCRIPTION`, `il4965_mod_params`, module params (`swcrypto`, `queues_num`, `11n_disable`, `amsdu_size_8K`, `fw_restart`).
- RX path:
  - Queue lifecycle: `il4965_rx_queue_reset()`, `il4965_rx_init()`, `il4965_rx_allocate()`, `il4965_rx_replenish()`, `il4965_rx_queue_restock()`, `il4965_rx_handle()`.
  - Packet handling: `il4965_hdl_rx_phy()`, `il4965_hdl_rx()`, `il4965_pass_packet_to_mac80211()`, `il4965_translate_rx_status()`, `il4965_calc_rssi()`.
- TX path:
  - Command building: `il4965_tx_cmd_build_basic()`, `il4965_tx_cmd_build_rate()`, `il4965_tx_cmd_build_hwcrypto()`.
  - Submission/reclaim: `il4965_tx_skb()`, `il4965_tx_queue_reclaim()`, `il4965_hw_txq_free_tfd()`, `il4965_hw_txq_attach_buf_to_tfd()`.
  - Aggregation: `il4965_tx_agg_start()`, `il4965_tx_agg_stop()`, `il4965_txq_agg_enable()`, `il4965_txq_agg_disable()`, `il4965_hdl_compressed_ba()`, `il4965_tx_status_reply_tx()`, `il4965_tx_status_reply_compressed_ba()`.
- Stats/calibration:
  - `il4965_hdl_stats()`, `il4965_hdl_c_stats()`, `il4965_rx_calc_noise()`, periodic timer `il4965_bg_stats_periodic()`.
- Device lifecycle:
  - Hardware init/up/down: `il4965_hw_nic_init()`, `__il4965_up()`, `__il4965_down()`, `il4965_alive_start()`, `il4965_alive_notify()`.
  - Firmware: `il4965_request_firmware()`, `il4965_load_firmware()`, `il4965_ucode_callback()`, `il4965_dealloc_ucode_pci()`.
  - PCI glue: `il4965_pci_probe()`, `il4965_pci_remove()`, `il4965_driver`.
- mac80211 hooks: `il4965_mac_ops`, especially `.start`, `.stop`, `.tx`, `.set_key`, `.ampdu_action`, `.sta_add`, `.channel_switch`, `.configure_filter`.
- Sysfs/debug: `temperature`, `tx_power`, optional `debug_level`.

**Dependencies.**
- Heavy reliance on shared iwlegacy infrastructure from `common.h` / `4965.h`: register accessors (`il_wr`, `_il_wr`, `il_rd_prph`, etc.), station management, scan helpers, calibration helpers, queue helpers, EEPROM helpers, rate tables, and status bits.
- Kernel/driver subsystems: PCI, DMA API, firmware loader, workqueues/timers/tasklets, mac80211/cfg80211, debugfs/sysfs.
- Firmware ABI is central: command IDs (`C_TX`, `C_SCAN`, `C_WEPKEY`, `C_CT_KILL_CONFIG`), notifications (`N_RX`, `N_STATS`, `N_ALIVE`, `N_COMPRESSED_BA`), and packed queue/descriptor formats (`TFD`, scheduler tables, RX/TX status words).

**Integration role.** This is the 4965-specific implementation layer that binds generic iwlegacy support to Linux wireless stack interfaces and the 4965 firmware/hardware ABI. `il4965_mac_ops` is the mac80211 entry surface; RX/TX handlers are the firmware event surface; PCI probe/remove is the bus integration surface.

**Risks.**
- Concurrency is complex: `il->lock`, `sta_lock`, `reg_lock`, `mutex`, timer/workqueue/tasklet contexts, and IRQ/tasklet handoff all interact. Incorrect lock ordering would be high-impact.
- DMA ownership transitions are delicate. RX pages can be consumed by upper layers (`rxb->page = NULL`) and TX uses explicit map/sync/unmap around command buffers and payloads.
- Aggregation state machine is brittle by nature: queue activation/deactivation, `tfds_in_queue`, BA timing, and reclaim logic must remain consistent across firmware responses.
- Firmware/header validation is narrow: `il4965_load_firmware()` only handles old header format variants shown here and relies on precise size matching.
- Error recovery is invasive: RF-kill, CT-kill, firmware assertions, and restart flows can tear down queues/stations/keys and reinitialize hardware asynchronously.

**Study notes.**
- Good reading order: PCI probe/setup -> `__il4965_up()` -> alive/firmware callbacks -> RX interrupt/tasklet -> TX submission/reclaim -> mac80211 ops.
- The file cleanly shows the boundary between host-side queue bookkeeping and firmware scheduler state; aggregation code is the densest ABI-sensitive area.
- Pair this file with `4965-debug.c` when tracing stats: stats are accumulated in `il4965_hdl_stats()`/`il4965_accumulative_stats()` here and exposed there.
