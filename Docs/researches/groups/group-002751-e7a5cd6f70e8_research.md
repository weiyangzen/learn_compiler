## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/init.c`
- Purpose: hardware/firmware bring-up and teardown for AR6003/AR6004 variants. It selects per-chip constants (`hw_list`), fetches firmware artifacts, writes host-interest/BMI registers, uploads board/OTP/fw/patch/testscript images, starts HTC/WMI, and configures per-vif WLAN defaults.
- Important symbols/config: `hw_list` is the core hardware table binding target version IDs to RAM addresses, board data locations, firmware filenames, UART/refclk settings, and workarounds. `WLAN_CONFIG_KEEP_ALIVE_INTERVAL` and `WLAN_CONFIG_DISCONNECT_TIMEOUT` become default firmware runtime policy. `ath6kl_init_fetch_firmwares()` prefers API5→API2 packaged firmware then falls back to API1 split files.
- Dependencies: heavily depends on BMI/diag/HTC/WMI/HIF layers via calls like `ath6kl_bmi_write_hi32()`, `ath6kl_diag_read32()`, `ath6kl_htc_conn_service()`, `ath6kl_wmi_*()`, `ath6kl_hif_power_on()`. `target.h` constants drive host-interest offsets and low-level register programming. Device tree support is limited to board file selection through `atheros,board-id`.
- Integration role: this is the bridge between transport-specific HIF init and upper cfg80211 operation. `ath6kl_init_hw_start()` powers the transport, configures target mode/submode, performs image upload, exits BMI, binds HTC endpoints, waits for `WMI_READY`, validates ABI, then pushes runtime wlan parameters. `ath6kl_stop_txrx()` and `ath6kl_init_hw_restart()` are also recovery-critical.
- Risks: many chip-specific magic addresses and version checks; wrong `hw_list` entry or firmware IE override can write to wrong RAM. Several error paths rely on partial cleanup only. Firmware API parsing trusts IE structure sizes except for selected fields; malformed firmware blobs can still influence reserved RAM, board addr, patch addr, and vif count. Board-file fallback explicitly allows booting with default calibration data, which may misconfigure hardware.
- Study notes: trace the lifecycle in this order: `ath6kl_init_hw_params()` → `ath6kl_init_fetch_firmwares()` → `ath6kl_configure_target()` → `ath6kl_init_upload()` → `ath6kl_bmi_done()` → `ath6kl_init_service_ep()` → `ath6kl_target_config_wlan_params()`. Pay attention to `fw_capabilities` and `vif_max` since later files use them for transport mapping and feature behavior.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/main.c`
- Purpose: general runtime helpers for station tracking, diagnostic window access, event handling, netdevice operations, AP client bookkeeping, multicast filter synchronization, and target stats accumulation.
- Important symbols/config: `ath6kl_find_sta*()` and `ath6kl_add_new_sta()/ath6kl_remove_sta()` maintain AP-side station state in `ar->sta_list`. Cookie helpers (`ath6kl_alloc_cookie`, `ath6kl_free_cookie`) back asynchronous HTC tx bookkeeping. `ath6kl_set_features()` toggles checksum offload by changing WMI RX metadata version. `ath6kl_set_multicast_list()` mirrors Linux multicast subscription state into firmware.
- Dependencies: depends on cfg80211 notification helpers (`cfg80211_new_sta`, `cfg80211_del_sta`, connection/mic failure reporting), WMI control commands, and HIF diag accessors. `ath6kl_read_fwlogs()` uses `target.h` host-interest and debug-log structures.
- Integration role: this file is the main glue between firmware events and kernel networking/cfg80211 state. Ready/connect/disconnect/scan-complete events update flags, queues, carrier state, aggregation state, and userspace notifications. Netdev ops expose the driver to the kernel data path.
- Risks: AP station handling assumes `aid - 1` is a valid array slot in `ath6kl_add_new_sta()`. Diagnostic reads/writes require 4-byte multiples and directly touch target memory. Multicast list programming mutates linked lists while issuing firmware commands; failures can leave host/firmware filter state temporarily divergent. Stats accumulation is additive and assumes event payload layouts are correct.
- Study notes: follow connect/disconnect behavior carefully because several flags (`CONNECTED`, `CONNECT_PEND`, `WMI_READY`, `CLEAR_BSSFILTER_ON_BEACON`) are later consumed by tx/rx and recovery paths. `ath6kl_set_multicast_list()` is also a good place to understand how firmware capability bits alter Linux-facing behavior.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/recovery.c`
- Purpose: firmware error detection and restart orchestration, including heartbeat polling and deferred recovery work.
- Important symbols/config: `ath6kl_recovery_err_notify()` sets reason bits in `fw_recovery.err_reason` and queues `recovery_work`. `ath6kl_recovery_hb_timer()` sends WMI challenge/response heartbeats and triggers recovery after `ATH6KL_HB_RESP_MISS_THRES` misses. `RECOVERY_CLEANUP` gates suspend/remove races.
- Dependencies: depends on init-layer restart (`ath6kl_init_hw_restart()`), WMI heartbeat command (`ath6kl_wmi_get_challenge_resp_cmd()`), workqueues, timers, and device state flags from `core.h`.
- Integration role: sits above transport and runtime layers as the self-healing mechanism. On failure it transitions `ar->state` to `ATH6KL_STATE_RECOVERY`, stops the heartbeat timer, restarts hardware, clears some fault flags, and resumes polling.
- Risks: state transitions are simple and mostly flag-based; concurrent suspend/remove/recovery paths can race if callers do not honor `RECOVERY_CLEANUP` and `ATH6KL_STATE_RECOVERY`. Error reasons are accumulated as bits but only reset opportunistically.
- Study notes: read together with `init.c` stop/start functions and `txrx.c` queue-full recovery trigger. The recovery path is intentionally minimal: it does not reconstruct state itself, it relies on full restart to do so.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/sdio.c`
- Purpose: SDIO HIF implementation for ath6kl. It provides synchronous/asynchronous SDIO I/O, BMI/diag access, scatter-gather support, IRQ handling, suspend/resume, and SDIO probe/remove.
- Important symbols/config: `struct ath6kl_sdio` owns `bus_request` pools, DMA bounce buffer, scatter request pool, async write queue, IRQ waitqueue, and `is_disabled` power state. `ath6kl_sdio_ops` exports the transport vtable used by core/init logic. Scatter can be real-SG or “virtual scatter” using a contiguous aligned buffer if host segment limits are too small.
- Dependencies: uses Linux MMC/SDIO APIs (`sdio_*`, `mmc_wait_for_req`, CMD52/CMD53 formatting), tracepoints from `trace.h`, target register constants from `target.h`, and core callbacks like `ath6kl_hif_rw_comp_handler()` and `ath6kl_hif_intr_bh_handler()`.
- Integration role: this is the transport backend for mailbox-based HTC (`ATH6KL_HTC_TYPE_MBOX`). Probe allocates the transport object, creates the ath6kl core, assigns HIF ops, configures block size/IRQ mode, and then core init takes over. Suspend/resume integrate cfg80211 power states with SDIO host PM flags.
- Risks: several address “fixups” around mailbox writes are labeled as ugly workarounds and are protocol-critical. Async queue shutdown must coordinate with bus request recycling and scatter completion. `ath6kl_sdio_stop()` asserts a fixed scatter free-queue depth (`WARN_ON(... != 4)`), which is brittle if allocation strategy changes. Bounce-buffer usage serializes unaligned/non-DMA-safe accesses with a mutex and can become a bottleneck.
- Study notes: understand three layers separately: `ath6kl_sdio_io()` for primitive transfers, window/BMI helpers for early boot access, and scatter/async queueing for runtime HTC traffic. The suspend path is also important because it chooses among WoW, deep sleep, and cut-power based on host PM capabilities and cfg80211 result codes.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/target.h`
- Purpose: register/ABI description for AR6003/AR6004 target interaction. It defines host-interest layout offsets, target address translation, board data sizes, debug-log structures, and numerous low-level register constants.
- Important symbols/config: `struct host_interest` is the shared memory contract used through `HI_ITEM(...)`; its field order is explicitly ABI-stable. `TARG_VTOP()` converts target virtual to physical addresses differently for AR6003 vs AR6004. Board-data sizing macros (`AR6003_BOARD_DATA_SZ`, `AR6004_BOARD_DATA_SZ`, etc.) directly control firmware upload slicing.
- Dependencies: consumed by init, main, and SDIO code for BMI/diag register access and firmware upload. The `SM`/`MS` bitfield helpers are used when programming clock/sleep registers.
- Integration role: this header is the canonical target-facing specification for all code that pokes registers or host-interest memory. It is effectively an ABI header between Linux driver and firmware/ROM.
- Risks: any change to `struct host_interest` layout breaks firmware compatibility; comments explicitly warn that positions must remain constant. Many numeric constants are magic hardware addresses with no type safety.
- Study notes: memorize the most reused pieces: `HI_ITEM()`, `TARG_VTOP()`, sleep/clock registers, and board data offsets. These explain most of the magic in `init.c` and `sdio.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/testmode.c`
- Purpose: nl80211 testmode command/event bridge for manufacturing/test firmware interaction.
- Important symbols/config: netlink attrs are `ATH6KL_TM_ATTR_CMD` and `ATH6KL_TM_ATTR_DATA`; supported command IDs are effectively only `ATH6KL_TM_CMD_TCMD`. `ATH6KL_TM_DATA_MAX_LEN` caps payload size at 5000 bytes.
- Dependencies: uses cfg80211 testmode skb helpers and sends raw payloads to firmware via `ath6kl_wmi_test_cmd()`. Incoming testmode responses are repackaged into cfg80211 events by `ath6kl_tm_rx_event()`.
- Integration role: provides a narrow userspace escape hatch for test firmware modes; the rest of the driver treats it as an auxiliary control path.
- Risks: payload contents are opaque to the driver; validation is limited to netlink attribute type/length presence. Unsupported commands return `-EOPNOTSUPP`.
- Study notes: this file is small by design. Pair it with `init.c` testmode firmware/testscript selection to see the full manufacturing-mode path.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/testmode.h`
- Purpose: compile-time interface for testmode support.
- Important symbols/config: under `CONFIG_NL80211_TESTMODE`, it declares `ath6kl_tm_rx_event()` and `ath6kl_tm_cmd()`. Otherwise it provides no-op inline stubs returning success/doing nothing.
- Dependencies: includes `core.h` for `struct ath6kl`, `wiphy`, and `wireless_dev` types.
- Integration role: lets the rest of the driver call testmode hooks without scattering `#ifdef` blocks.
- Risks: the stubbed `ath6kl_tm_cmd()` returns `0`, so callers must not interpret success as actual support when testmode is disabled.
- Study notes: simple but important for understanding why testmode calls may compile out cleanly.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/trace.c`
- Purpose: tracepoint definition instantiation and symbol export.
- Important symbols/config: `CREATE_TRACE_POINTS` before including `trace.h` causes actual tracepoint objects to be emitted. Only `ath6kl_sdio` and `ath6kl_sdio_scat` are exported explicitly here.
- Dependencies: depends entirely on `trace.h` macro definitions and Linux tracepoint/module infrastructure.
- Integration role: build-time companion to `trace.h`; without it, trace events would have declarations but no definitions.
- Risks: minimal; export surface is intentionally small.
- Study notes: read with `trace.h`, not in isolation.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/trace.h`
- Purpose: all driver tracepoint declarations for WMI, SDIO, HTC, and logging events.
- Important symbols/config: `TRACE_EVENT` blocks cover command/event payload capture (`ath6kl_wmi_cmd`, `ath6kl_wmi_event`), SDIO transfers including scatter payload flattening, HTC tx/rx, and structured log emission. When `CONFIG_ATH6KL_TRACING` is disabled, macros collapse to empty inline functions. `ath6kl_get_wmi_id()` extracts command IDs from WMI headers for trace labeling.
- Dependencies: needs `wmi.h` and `hif.h` types for event payload interpretation. Runtime callers are spread across SDIO, txrx, and likely debug/WMI code not shown here.
- Integration role: provides observability hooks without changing functional control flow. It also acts as a schema for what the driver considers important runtime events.
- Risks: tracepoints copy full payload buffers into dynamic trace arrays; large or frequent transfers can be expensive when tracing is enabled. The scatter trace concatenates all segment data, which can amplify overhead further.
- Study notes: useful for reverse-engineering packet formats because tracepoints expose buffer contents at key boundaries: WMI, HTC, and SDIO.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/txrx.c`
- Purpose: data/control transmit and receive paths, AP/U-APSD power-save queuing, IBSS endpoint mapping, HTC completion handling, RX buffer refill, and AMPDU/A-MSDU receive-side aggregation/reordering.
- Important symbols/config: `ath6kl_data_tx()` builds WMI data headers, handles checksum-offload metadata, maps access classes to HTC endpoints, and enqueues through HTC cookies. `ath6kl_rx()` strips HTC/WMI/meta headers, handles AP station power-save transitions, performs optional dot11/dot3 conversion, and runs reorder logic. Aggregation state is managed by `aggr_*` helpers and per-TID `hold_q`.
- Dependencies: depends on WMI helpers for header conversion, metadata handling, power-save commands, and pstream creation; on HTC for async tx/rx and endpoint flow control; on cfg80211/netdevice state managed elsewhere; on `init.c`’s `ath6kl_buf_alloc()` for receive buffer allocation.
- Integration role: this is the live data plane between Linux networking and firmware. It is also a major policy layer: AP multicast buffering, per-station U-APSD service periods, intra-BSS forwarding, checksum offload, and RX aggregation all live here.
- Risks: heavy flag/state coupling across `ar`, `vif`, and `sta`. Reorder logic is subtle and uses sliding windows plus timeout recovery; sequence handling bugs would manifest as drops, replays, or leaks. AP power-save code queues live skbs and management buffers under spinlocks, so teardown/recovery ordering matters. Some paths consume/requeue skbs conditionally, making ownership easy to misread.
- Study notes: split study into four passes: control tx/cookie accounting, normal data tx path, AP power-save/U-APSD behavior, and RX aggregation/reorder path. `ath6kl_tx_complete()` and `ath6kl_rx()` are the highest-value entry points for understanding steady-state behavior.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/usb.c`
- Purpose: USB HIF implementation for ath6kl. It provides BMI/diag control transfers, bulk/int endpoint setup, URB pool management, async tx/rx completion, and USB probe/disconnect/PM hooks.
- Important symbols/config: `struct ath6kl_usb` owns endpoint pipes, diag control buffers, a workqueue, and backpointer to core. `struct ath6kl_usb_pipe` tracks URB pools and completion queues per logical pipe. `ath6kl_usb_ops` exposes the USB transport vtable, using pipe-based HTC (`ATH6KL_HTC_TYPE_PIPE`) instead of mailbox mode.
- Dependencies: built on Linux USB core APIs (`usb_control_msg`, bulk URBs, anchors, endpoint descriptors). It calls core entry points like `ath6kl_core_create/init/cleanup/destroy`, `ath6kl_core_rx_complete()`, and `ath6kl_core_tx_complete()`. Firmware file declarations at the bottom mirror init-time expectations for USB-supported hardware.
- Integration role: transport backend for USB variants. Probe creates the transport, discovers endpoints, allocates URB pools, creates the core object, sets HIF ops and transport-specific parameters (`block_size`, `bmi.max_data_size`), then hands control to core init.
- Risks: URB pool depletion causes immediate send failure. RX/TX completion work runs asynchronously from URB callbacks and depends on correct skb ownership handoff. USB control-message BMI/diag paths copy through shared buffers; callers must serialize correctly through the higher layers. Suspend/resume support is shallow compared with SDIO and explicitly does not support cfg80211 WoW.
- Study notes: unlike SDIO, USB has no scatter implementation and relies on endpoint pipe mapping (`ath6kl_usb_map_service_pipe()`) for QoS separation. Study the logical pipe map first, then URB lifecycle, then control-message-based BMI/diag access.
