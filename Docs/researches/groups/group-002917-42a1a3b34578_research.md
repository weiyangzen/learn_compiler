## `sources/bpf-next/drivers/net/wireless/ti/wlcore/main.c`
- Purpose: core mac80211/cfg80211 driver body for TI `wlcore`; owns device lifecycle, firmware boot/recovery, IRQ handling, interface/STA state, key management, scan orchestration hooks, channel context handling, WoWLAN setup, and `ieee80211_ops` registration.
- Important symbols/configuration: `wl1271_ops` is the central mac80211 vtable; module params `debug_level`, `fwlog`, `fwlog_mem_blocks`, `bug_on_recovery`, `no_recovery` directly alter runtime behavior. Recovery state is driven by `wl->state` plus flags like `WL1271_FLAG_RECOVERY_IN_PROGRESS`, `WL1271_FLAG_INTENDED_FW_RECOVERY`, `WL1271_FLAG_IN_ELP`, `WL1271_FLAG_SUSPENDED`. Static capability tables include rates/channels for 2.4/5 GHz.
- Dependencies: heavily calls into firmware command/ACX/hw abstraction layers (`wl1271_acx_*`, `wl12xx_cmd_*`, `wlcore_hw_*`, `wlcore_raw_*`, `wlcore_scan`, `wl1271_ps_set_mode`, sysfs/debugfs/testmode helpers). Uses mac80211 iteration, workqueues, timers, runtime PM, threaded IRQs, and platform-device resources.
- Integration role: this file is the control plane glue between Linux wireless stack and chip-specific ops supplied elsewhere via `wl->ops`; bus backends only provide transport/power, while `main.c` owns higher-level policy/state transitions.
- Risks: lock/PM ordering is subtle and intentionally releases `wl->mutex` in a few recovery/stop paths; correctness depends on state flags staying coherent. Several flows special-case recovery/suspend/ROC/scan interactions, so missed flag transitions can cause stuck queues or spurious recovery. Firmware selection depends on cached VIF counts and intended recovery to switch single-role vs multi-role images.
- Study notes: trace `wlcore_probe`/`wlcore_nvs_cb` -> `wl1271_init_ieee80211` -> `wl1271_register_hw` for bring-up; `wl1271_op_add_interface`/`__wl1271_op_remove_interface` for role lifetime; `wlcore_irq_locked` + `wlcore_fw_status` for fast-path interrupt processing; `wl1271_recovery_work` for failure semantics.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/ps.c`
- Purpose: station/AP power-save helpers, both firmware-side station PS mode changes and AP-side per-link mac80211 PS transitions.
- Important symbols/configuration: `wl1271_ps_set_mode()` maps driver PS mode requests to wake-up conditions, firmware PS command, and optional BET enablement for low-rate 2.4 GHz links. `wl12xx_ps_link_start()` / `wl12xx_ps_link_end()` synchronize AP client sleep state with mac80211 and `wl->ap_ps_map`.
- Dependencies: uses ACX/command helpers (`wl1271_acx_wake_up_conditions`, `wl1271_cmd_ps_mode`, `wl1271_acx_bet_enable`) and tx queue accounting (`wl1271_ps_filter_frames`, `wl1271_handle_tx_low_watermark`).
- Integration role: called from core state logic in `main.c` when entering station PS, when firmware link-PS bitmaps change, and during firmware-switch preparation.
- Risks: `wl1271_ps_filter_frames()` drains queued packets and reports them as filtered; queue counters must remain in sync with actual SKB queues. AP PS transitions rely on being able to resolve a live `ieee80211_sta` via stored MAC address.
- Study notes: distinguish station-global PS (`WLVIF_FLAG_IN_PS`) from AP per-client PS (`wl->ap_ps_map` / `wl->ap_fw_ps_map`); the former is firmware mode, the latter is host-side buffering policy.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/ps.h`
- Purpose: small public header for wlcore PS support.
- Important symbols/configuration: exports `wl1271_ps_set_mode()`, `wl12xx_ps_link_start()`, `wl12xx_ps_link_end()`, and timeout constant `WL1271_PS_COMPLETE_TIMEOUT`.
- Dependencies: includes `wlcore.h` and `acx.h`, so callers get core types plus PS-mode enum definitions.
- Integration role: shared contract between core logic and PS implementation.
- Risks: minimal; only notable point is that timeout constant is policy carried in a header.
- Study notes: this header defines no private state, only entry points and one timeout macro.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/rx.c`
- Purpose: receive path implementation, from firmware RX descriptors through host buffer reads, SKB construction, rx status population, deferred delivery, and WoWLAN RX filter programming helpers.
- Important symbols/configuration: `wlcore_rx()` batches reads from firmware RX descriptors into `wl->aggr_buf`; `wl1271_rx_handle_data()` parses `struct wl1271_rx_descriptor`, handles logger packets, allocates SKBs, and queues them on `deferred_rx_queue`. Alignment behavior depends on `WLCORE_QUIRK_RX_BLOCKSIZE_ALIGN` and descriptor flags.
- Dependencies: uses hw abstraction for packet length/alignment/csum prep, raw memory reads, deferred work (`netstack_work`), and rate mapping via `wlcore_rate_to_idx()`. PM-specific filter helpers call `wl1271_acx_set_rx_filter`.
- Integration role: called from `wlcore_irq_locked()` after firmware status fetch; feeds mac80211 asynchronously through `wl1271_netstack_work`.
- Risks: RX parsing trusts firmware descriptors for packet sizing and alignment, so quirk mismatches would corrupt SKB layout. Logger frames share the same path and append into a single page-backed FW log buffer, making truncation behavior relevant. `wl1271_rx_handle_data()` intentionally drops frames on allocation failure without backpressure.
- Study notes: follow descriptor fields from `rx.h`; `active_hlids` collection at the end is only for RX-streaming rearm logic, not generic RX accounting.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/rx.h`
- Purpose: RX ABI/header definitions for wlcore firmware descriptors, buffer layout, and filter APIs.
- Important symbols/configuration: defines descriptor bitfields (`WL1271_RX_DESC_*`), buffer-size extraction masks, alignment flags, RX classes, `enum wl_rx_buf_align`, and packed `struct wl1271_rx_descriptor`.
- Dependencies: pulls in `<linux/bitops.h>` and relies on `struct wl1271`, `struct wl_fw_status`, `struct wl12xx_rx_filter`, and `enum nl80211_band` from broader wlcore/kernel headers.
- Integration role: shared format contract between transport-independent RX code and firmware/hardware-specific helpers.
- Risks: bit definitions are ABI-sensitive; any mismatch with firmware descriptor encoding would break RSSI, encryption, or sizing logic. Prototype name mismatch is visible: header declares `wl1271_rate_to_idx`, implementation exports `wlcore_rate_to_idx`.
- Study notes: the descriptor status comments are worth reading alongside `wl1271_rx_status()` to see which fields are consumed vs ignored.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/scan.c`
- Purpose: scan state machine support for immediate and scheduled scans, including completion handling and channel parameter construction.
- Important symbols/configuration: `wl1271_scan_complete_work()` finalizes scan state, restores probe-request template when associated, and triggers recovery on failed scan. `wlcore_set_scan_chan_params()` and `wlcore_scan_get_channels()` build firmware channel lists with dwell times from `wl->conf.scan` or `wl->conf.sched_scan`.
- Dependencies: uses runtime PM, mac80211 active-interface iteration, firmware command helpers, and `wl->ops->scan_start` / sched-scan command path.
- Integration role: `main.c` invokes `wlcore_scan()` from hw-scan hooks and sched-scan helpers through `wl->ops`; this file owns common scan bookkeeping in `wl->scan`.
- Risks: scan completion work assumes `wl->scan_wlvif` remains valid until cleanup; recovery and interface teardown paths must reset scan state carefully. Passive/active/DFS classification is driven from channel flags and requested SSIDs, so misclassification changes regulatory behavior.
- Study notes: the channel packing logic separates 2.4 active/passive, 5 GHz passive/DFS/active, and counts “passive-active” channels 12-14 specially.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/scan.h`
- Purpose: public scan definitions shared across wlcore code.
- Important symbols/configuration: exports scan entry points, timeout `WL1271_SCAN_TIMEOUT`, scan-state enum, `struct conn_scan_ch_params`, sched-scan SSID structures, `struct wlcore_scan_channels`, and scan-type/filter enums.
- Dependencies: includes `wlcore.h`; struct layout is firmware-command-facing and uses packed fields/LE types.
- Integration role: configuration/ABI header for common scan setup and lower-level scan command builders implemented elsewhere.
- Risks: constants like `MAX_CHANNELS_5GHZ`, `SCHED_SCAN_MAX_SSIDS`, and packed struct formats are firmware-facing contracts.
- Study notes: comments explain why some maxima are larger than a specific chip family actually uses; this matters when comparing wl12xx and wl18xx code paths.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/sdio.c`
- Purpose: SDIO transport glue that exposes bus read/write/power ops to wlcore and instantiates the appropriate platform child device from an SDIO function.
- Important symbols/configuration: `sdio_ops` provides `.read/.write/.power/.set_block_size`; module param `dump` enables raw transfer hex dumps. OF match data selects family-specific firmware/NVS defaults (`wl127x`, `wl128x`, `wl18xx`).
- Dependencies: Linux SDIO/MMC stack, runtime PM for card power, OF IRQ parsing, and `platform_device_*` APIs. Reads/writes special-case `HW_ACCESS_ELP_CTRL_REG` via function 0.
- Integration role: bridge layer between bus enumeration and the generic wlcore platform driver. It packages IRQ and wakeirq resources plus `wlcore_platdev_data`.
- Risks: power-on uses `mmc_hw_reset()` unconditionally to guarantee a power cycle for firmware programming; that is transport-critical behavior. Family detection uses SDIO revision to distinguish wl18xx from wl12xx because device IDs collide.
- Study notes: `wl1271_suspend()` only negotiates MMC keep-power for WoWLAN; actual WLAN suspend/resume logic lives in core `main.c`.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/spi.c`
- Purpose: SPI transport glue implementing TI WSPI framing, busy-word polling, regulator power control, and platform child-device creation.
- Important symbols/configuration: WSPI command bitfield macros define on-wire transactions. `spi_ops` exposes `.read/.write/.reset/.init/.power/.set_block_size`. `SPI_AGGR_BUFFER_SIZE` and `WSPI_MAX_CHUNK_SIZE` shape transfer chunking.
- Dependencies: Linux SPI core, CRC7 helper, regulator framework, OF matching, IRQ resources, and platform-device plumbing. Raw accesses use shared buffers hanging off `struct wl1271` (`buffer_cmd`, `buffer_busyword`).
- Integration role: SPI equivalent of `sdio.c`; supplies transport/power semantics while deferring WLAN logic to the core platform device selected by family.
- Risks: busy-word polling timeout causes the function to zero the destination buffer and return success in one path, which can hide hard SPI failures from callers. ELP wakeup writes are intentionally duplicated because the first one may fail due to hardware latency.
- Study notes: WSPI init is a two-step sequence: special init frame, then extra clocks with inverted chip select; this is board/ASIC bring-up logic, not generic SPI behavior.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/sysfs.c`
- Purpose: sysfs surface for Bluetooth coexistence toggling, hardware PG version reporting, and host-side firmware log extraction.
- Important symbols/configuration: `bt_coex_state` reads/writes `wl->sg_enabled`; `hw_pg_ver` exposes `wl->hw_pg_ver`; binary attr `fwlog` drains `wl->fwlog` and compacts the remaining bytes in place.
- Dependencies: runtime PM for applying coexistence changes to live firmware, ACX SG enable command, and `wl->mutex` for serialization.
- Integration role: initialized from core bring-up after hardware registration and freed during teardown.
- Risks: `fwlog` is destructive-read only; consumers cannot seek and old log bytes are discarded after read. `bt_coex_state_store()` treats parse failures as non-fatal from userspace perspective and still returns `count`.
- Study notes: `wlcore_free_hw()` sets `wl->fwlog_size = -1` under mutex to unblock/terminate readers cleanly.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/sysfs.h`
- Purpose: minimal header for sysfs lifecycle hooks.
- Important symbols/configuration: declares `wlcore_sysfs_init()` and `wlcore_sysfs_free()`.
- Dependencies: relies on `struct wl1271` being visible to includers through prior headers.
- Integration role: lets core bring-up/teardown register and unregister the sysfs surface.
- Risks: none beyond ordinary init/free pairing.
- Study notes: purely an interface header; all behavior is in `sysfs.c`.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/testmode.c`
- Purpose: cfg80211 testmode/netlink command handler for manufacturing/diagnostic access, including raw test/configure/interrogate, PLT mode control, FEM detect, and MAC retrieval.
- Important symbols/configuration: defines stable testmode command/attribute enums and `wl1271_tm_policy`; `WL1271_TM_MAX_DATA_LENGTH` caps netlink payload size. `wl1271_tm_cmd()` is the dispatch entry registered in `ieee80211_ops`.
- Dependencies: cfg80211 testmode reply helpers, runtime PM, firmware command helpers (`wl1271_cmd_test/interrogate/configure`), and PLT lifecycle functions from `main.c`.
- Integration role: optional diagnostics API exposed through nl80211 testmode, with some ABI compatibility preserved by retaining unused command IDs.
- Risks: several commands require the core to be `WLCORE_STATE_ON`, while `GET_MAC` requires PLT mode. In `PLT_CHIP_AWAKE` mode, only `SET_PLT_MODE` is allowed. The ABI is effectively frozen by numeric command IDs and attribute meanings.
- Study notes: `wl1271_tm_detect_fem()` temporarily enters PLT detect mode, replies with `wl->fem_manuf`, then always stops PLT; that flow is a good example of how testmode wraps core state transitions.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/testmode.h`
- Purpose: header for the cfg80211 testmode entry point.
- Important symbols/configuration: declares `wl1271_tm_cmd(struct ieee80211_hw *, struct ieee80211_vif *, void *data, int len)`.
- Dependencies: includes `<net/mac80211.h>` for public wireless types.
- Integration role: used by `main.c` through `CFG80211_TESTMODE_CMD(wl1271_tm_cmd)` in `wl1271_ops`.
- Risks: interface is ABI-adjacent because it plugs directly into cfg80211 testmode dispatch.
- Study notes: minimal header; the meaningful ABI details live in `testmode.c` enums and nla policy.
