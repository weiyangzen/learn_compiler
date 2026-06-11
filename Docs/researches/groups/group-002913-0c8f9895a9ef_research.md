## `sources/bpf-next/drivers/net/wireless/st/cw1200/txrx.c`
Purpose: core CW1200 datapath implementation, covering TX preparation, TX policy caching/upload, RX decode, TX confirmations, key bookkeeping, and AP link-ID lifecycle.

Important symbols/configuration: `tx_policy_build/find/get/put/upload` translate mac80211 retry tables into firmware retry-policy slots; `cw1200_tx()` runs the TX pipeline (`calc_link_ids`, PM/TID/crypto/alignment/action checks, WSM header build, BT priority, rate policy, queueing); `cw1200_rx_cb()` decodes `wsm_rx`, strips crypto/TSF metadata, handles PS-Poll, beacons, action frames, and early AP-mode RX buffering; link-ID helpers (`cw1200_find_link_id`, `cw1200_alloc_link_id`, `cw1200_link_id_gc_work`) maintain AP peer mapping and garbage collection.

Dependencies: heavy coupling to mac80211 (`ieee80211_*`, tx/rx status, STA buffering), CW1200 queue/BH/workqueue infrastructure, firmware WSM API (`wsm_set_tx_rate_retry_policy`, `wsm_reset`, `wsm_map_link`), Linux locking primitives, and debug helpers.

Integration role: this is the boundary between mac80211 packets and firmware transport. It converts host-side policy/state into firmware-friendly headers, queue entries, retry tables, and link IDs, then reverses the process on RX and TX-confirm paths.

Risks: many firmware-specific workarounds and magic behaviors are embedded here (rate-policy injection, requeue handling, action-frame filtering, listen-interval rewrite); correctness depends on careful lock ordering between TX queues, `ps_state_lock`, and `tx_policy_cache.lock`; malformed skb headroom/alignment causes hard drops; AP link-ID reclamation is stateful and timing-dependent; some `BUG_ON`/`WARN_ON` paths assume queue/accounting invariants hold.

Study notes: trace `cw1200_tx()` with `struct cw1200_txpriv`, then follow `wsm_get_tx()`/`cw1200_tx_confirm_cb()` to see full lifetime of one frame; separately study `cw1200_rx_cb()` for firmware-to-mac80211 metadata conversion and AP power-save behavior.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/txrx.h`
Purpose: public datapath interface and TX-policy cache definitions for the CW1200 driver.

Important symbols/configuration: `struct tx_policy` is a compact retry-table representation (`tbl/raw`, `defined`, `usage_count`, `retry_count`, `uploaded`); `struct tx_policy_cache` stores 8 cache entries with `used`/`free` LRU-style lists guarded by `lock`; exports TX/RX entry points, key helpers, and link-ID work functions; `CW1200_LINK_ID_GC_TIMEOUT` fixes AP link-ID GC cadence.

Dependencies: depends on forward-declared CW1200, WSM, sk_buff, mac80211, and Linux list/spinlock types.

Integration role: binds the datapath implementation to the rest of the driver by exposing queue/policy, RX/TX callback, and security/link-ID management APIs.

Risks: cache size is fixed at 8, so firmware retry-policy pressure is part of the design; ABI/layout of `struct tx_policy` matters because `txrx.c` compares raw bytes and uploads packed tables directly.

Study notes: read this with `txrx.c`; the header is small but it reveals the firmware-facing retry-policy model and which TX/RX/link-ID functions are intended as cross-module hooks.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/wsm.c`
Purpose: implementation of the CW1200 WSM host interface: command serialization, confirmations/indications, TX port locking, RX dispatch, and WSM buffer management.

Important symbols/configuration: `WSM_GET/PUT` macros implement packed little-endian protocol parsing/serialization with underflow/nomem exits; `wsm_cmd_send()` serializes a command through `priv->wsm_cmd`, wakes BH, waits with timeout, and kills BH on stuck firmware; request helpers (`wsm_configuration`, `wsm_join`, `wsm_scan`, `wsm_write_mib`, etc.) marshal specific WSM commands; `wsm_handle_rx()` demultiplexes confirms vs indications and invokes callbacks such as `cw1200_tx_confirm_cb()` and `cw1200_rx_cb()`; `wsm_get_tx()` arbitrates between pending commands and queued data frames.

Dependencies: CW1200 core state, BH thread/wakeups, queue implementation, mac80211 frame inspection, workqueue callbacks, and definitions from `wsm.h`.

Integration role: this is the firmware protocol engine. Higher layers call typed helpers; lower BH/RX paths call `wsm_handle_rx()` and `wsm_get_tx()` to move bytes to and from firmware.

Risks: protocol parsing is fragile and firmware-trust-sensitive; timeout handling is intentionally aggressive and can terminate BH on stuck firmware; command completion is synchronized via shared state and waitqueues, so races matter; many request IDs are literal numeric constants; TX arbitration mixes command priority, queue state, power-save masks, and firmware quirks in one path.

Study notes: start with `wsm_cmd_send()` and `wsm_handle_rx()` to understand request/response lifecycle, then inspect `wsm_get_tx()` plus `wsm_handle_tx_data()` to see how queued 802.11 frames are turned into firmware submissions.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/wsm.h`
Purpose: protocol header for CW1200 WSM, defining command IDs, status codes, bitfields, packed message structs, inline MIB helpers, and TX/RX buffer/control APIs.

Important symbols/configuration: protocol constants cover rates, scan modes, PM, queue IDs, HT flags, RX/TX status bits, MIB IDs, events, and request/response IDs; `struct wsm_tx` and `struct wsm_rx` define firmware packet metadata; `struct wsm_cmd` and `struct wsm_buf` are the runtime command/buffer primitives; many inline helpers (`wsm_set_rx_filter`, `wsm_set_tx_rate_retry_policy`, `wsm_set_template_frame`, etc.) reduce common MIB writes to typed calls.

Dependencies: Linux packed integer types, spinlocks, sk_buff, and `struct cw1200_common`.

Integration role: this is the contract between CW1200 driver code and firmware transport, plus the internal API surface used by `wsm.c` and datapath/control modules.

Risks: packed layouts and bit assignments are ABI-critical; several helpers compute payload sizes dynamically, so callers must fill `num`/length fields correctly; numerous undocumented or firmware-specific fields are exposed without strong validation.

Study notes: treat this as the WSM protocol map. The most useful anchors are `struct wsm_tx`, `struct wsm_tx_confirm`, `struct wsm_rx`, MIB IDs, and the queue/link-ID encoding macros.

## `sources/bpf-next/drivers/net/wireless/ti/Kconfig`
Purpose: top-level TI wireless vendor menu in Kconfig.

Important symbols/configuration: `config WLAN_VENDOR_TI` gates TI wireless options and defaults to `y`; it sources sub-Kconfigs for `wl1251`, `wl12xx`, `wl18xx`, and finally `wlcore`, with a note that `wlcore` stays last for automatic dependencies.

Dependencies: standard kernel Kconfig structure and the TI driver subdirectories.

Integration role: provides the vendor grouping that exposes TI wireless drivers in kernel configuration.

Risks: ordering matters for dependency resolution, explicitly for `wlcore`.

Study notes: this file is purely configuration topology; the noteworthy detail is that `wlcore` is intentionally sourced last.

## `sources/bpf-next/drivers/net/wireless/ti/Makefile`
Purpose: top-level TI wireless build wiring.

Important symbols/configuration: conditionally builds `wlcore/`, `wl12xx/`, `wl1251/`, and `wl18xx/` directories based on `CONFIG_*`.

Dependencies: kernel kbuild.

Integration role: connects Kconfig selections to actual subdirectory builds.

Risks: minimal; correctness is mostly about matching config symbols to directory names.

Study notes: useful only as a build map.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/Kconfig`
Purpose: wl1251-specific Kconfig definitions for core driver and transport frontends.

Important symbols/configuration: `WL1251` depends on `MAC80211` and selects `FW_LOADER` and `CRC7`; `WL1251_SPI` depends on `WL1251 && SPI_MASTER`; `WL1251_SDIO` depends on `WL1251 && MMC`; module names are documented as `wl1251`, `wl1251_spi`, and `wl1251_sdio`.

Dependencies: mac80211 plus bus-specific kernel subsystems.

Integration role: exposes the core chipset driver and its SPI/SDIO transport variants to kernel configuration.

Risks: transport drivers are separately selectable, so build/runtime expectations depend on picking the matching bus backend.

Study notes: the split implies a shared core with bus-specific shims, which matches the `Makefile` object layout.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/Makefile`
Purpose: kbuild object composition for wl1251.

Important symbols/configuration: `wl1251-objs` aggregates core modules (`main.o`, `event.o`, `tx.o`, `rx.o`, `ps.o`, `cmd.o`, `acx.o`, `boot.o`, `init.o`, `debugfs.o`, `io.o`); `wl1251_spi-objs` and `wl1251_sdio-objs` add bus files; config symbols map to final modules.

Dependencies: kernel kbuild and the corresponding source files.

Integration role: shows the wl1251 subsystem decomposition and how bus-specific modules layer on top of the shared core.

Risks: module composition reveals initialization/runtime coupling; missing any core object would break large parts of the driver.

Study notes: this is a quick architectural index for the wl1251 directory.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/acx.c`
Purpose: implementation of wl1251 ACX configuration/interrogation helpers used to program firmware information elements and retrieve firmware state.

Important symbols/configuration: nearly every function allocates a packed ACX request struct, fills fields, and calls `wl1251_cmd_configure()` or `wl1251_cmd_interrogate()`; examples include power save (`wl1251_acx_sleep_auth`, `wl1251_acx_wake_up_conditions`), RF/preamble/RTS (`wl1251_acx_tx_power`, `wl1251_acx_set_preamble`, `wl1251_acx_rts_threshold`), filters/monitoring (`wl1251_acx_rx_config`, `wl1251_acx_beacon_filter_*`, `wl1251_acx_low_rssi`, `wl1251_acx_arp_ip_filter`), QoS (`wl1251_acx_ac_cfg`, `wl1251_acx_tid_cfg`), memory/datapath (`wl1251_acx_mem_cfg`, `wl1251_acx_data_path_params`), and BT coexistence (`wl1251_acx_sg_enable`, `wl1251_acx_sg_cfg`).

Dependencies: wl1251 command layer, ACX structure/constant definitions, register/constants from `reg.h`, and power-save helpers.

Integration role: central firmware-control library for the wl1251 core. Other modules use it to translate driver policy into firmware configuration words and query stats/version/memory maps.

Risks: many hardware/firmware defaults are hardcoded; error handling is mostly shallow logging plus return codes; several comments flag uncertainty or incomplete behavior (`FIXME` in data-path params and PD threshold); allocation-per-command is simple but chatty.

Study notes: this file is easiest to understand by grouping functions into themes: identity/keys, power-save, RF/MAC tuning, filtering/roaming, QoS, memory/datapath, stats/version. Most functions are thin wrappers around ACX structs from `acx.h`.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/acx.h`
Purpose: protocol and structure definitions for wl1251 ACX information elements, stats blocks, QoS config, memory config, filters, and event-related constants.

Important symbols/configuration: `struct acx_header` prefixes ACX payloads with command/id/length; packed structs define every firmware IE used by `acx.c`, including RX config, multicast filters, RSSI thresholds, beacon filtering, BT coexistence, memory/queue config, TSF/statistics, and ARP filtering; enums and macros define ACX IDs, defaults, thresholds, queue counts, interrupt bits, and event masks.

Dependencies: `wl1251.h`, `cmd.h`, kernel integer types, endian annotations.

Integration role: this header is the wl1251 firmware ABI description for ACX configure/interrogate operations. It is foundational for boot, command, stats, QoS, and PM code.

Risks: packed structs and numeric IDs are ABI-critical; several structures include undocumented or loosely documented fields; some constants look typo-prone or legacy-derived (`CFG_RX_FILTER_NULTI`, `STATION_WONE_INDEX`), so careful cross-checking matters.

Study notes: use this as the reference for any `wl1251_acx_*` helper. The most important pieces are `acx_header`, the RX/filter/QoS structs, memory-config structs, statistics block, and the ACX enum values near the bottom.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/boot.c`
Purpose: firmware/NVS boot path for wl1251, including reset, low-level PLL/init sequencing, firmware upload, NVS upload, and transition into running mode.

Important symbols/configuration: `wl1251_boot_soft_reset()` drives reset polling and disables RX/TX; `wl1251_boot_init_seq()` programs many low-level registers using a `LUT` indexed by reference clock; `wl1251_boot_upload_firmware()` streams firmware chunks into download memory partitions; `wl1251_boot_upload_nvs()` parses an NVS format with burst writes followed by tables; `wl1251_boot_run_firmware()` releases CPU halt, waits for `WL1251_ACX_INTR_INIT_COMPLETE`, fetches mailbox addresses, enables interrupts/events, and reads firmware version; `wl1251_boot()` orchestrates the full sequence.

Dependencies: direct register/memory IO helpers, SPI-related platform behavior, event/ACX helpers, firmware/NVS buffers stored in `struct wl1251`.

Integration role: this is the wl1251 device bring-up pipeline that must succeed before command/event/datapath modules can operate.

Risks: highly hardware-specific magic register programming with little abstraction; timeouts/polls are manual; NVS parsing assumes a specific blob layout; firmware length must be 4-byte aligned; partition switching during upload is error-prone; failure paths can leave partially initialized device state.

Study notes: read `wl1251_boot()` first, then drill into the three main phases: reset/NVS, init-sequence register programming, firmware upload/run. `boot.c` is the most firmware-loader-like file in this subset.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/boot.h`
Purpose: public declarations for wl1251 boot routines and init-loop timing constants.

Important symbols/configuration: exports soft reset, init sequence, firmware run, interrupt enable, and top-level boot entry; `INIT_LOOP` and `INIT_LOOP_DELAY` parameterize firmware-init polling in `boot.c`.

Dependencies: `wl1251.h`.

Integration role: small interface header used by the rest of the wl1251 core during startup.

Risks: timing constants are part of boot robustness and can affect hardware bring-up behavior.

Study notes: mainly useful as the public summary of boot entry points.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/cmd.c`
Purpose: wl1251 command mailbox transport and implementations of higher-level firmware commands such as interrogate/configure, join, scan, power-save, templates, and VBM updates.

Important symbols/configuration: `wl1251_cmd_send()` writes a command buffer to `cmd_box_addr`, triggers firmware, polls for `WL1251_ACX_INTR_CMD_COMPLETE`, and enforces `WL1251_COMMAND_TIMEOUT`; `wl1251_cmd_interrogate()` and `wl1251_cmd_configure()` wrap ACX reads/writes; specialized helpers construct specific command structs (`wl1251_cmd_join`, `wl1251_cmd_scan`, `wl1251_cmd_ps_mode`, `wl1251_cmd_template_set`, `wl1251_cmd_trigger_scan_to`).

Dependencies: mailbox/register/memory IO, ACX definitions, power-save code, cfg80211 channel types, and `wl1251.h` runtime state.

Integration role: this is the synchronous firmware command path used by ACX config, scan/join control, template programming, and datapath enable/disable operations.

Risks: polling-based completion can stall for up to command timeout; commands assume DMA-safe buffers and 4-byte alignment; some fields use reversed BSSID layout or firmware-specific quirks; error checking varies by command, with some commands only validating transport completion and not detailed status.

Study notes: understand `wl1251_cmd_send()` first. Most other functions are message builders around it. Compare `cmd_scan` and `cmd_join` for how runtime driver state is encoded into firmware requests.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/cmd.h`
Purpose: command protocol definitions for wl1251 mailbox commands, command headers/status codes, and request payload layouts.

Important symbols/configuration: `enum wl1251_commands` lists firmware command IDs; `struct wl1251_cmd_header` is the common mailbox header; structs define payloads for scan, join, path enable/disable, packet templates, VBM/TIM updates, PS mode, trigger-scan timeout, memory read/write, and key programming; constants include `WL1251_COMMAND_TIMEOUT`, scan options/durations, command status codes, and key/action types.

Dependencies: `wl1251.h`, cfg80211/mac80211 channel and SSID types.

Integration role: provides the ABI contract used by `cmd.c` and higher layers that need to prepare firmware commands.

Risks: all packed layouts are firmware-facing; several commands encode legacy/obsolete fields that still must be filled correctly; scan/join/key structures mix host endianness and little-endian fields, so callers must be precise.

Study notes: the most important runtime structs are `cmd_join`, `wl1251_cmd_scan`, `wl1251_cmd_ps_params`, and `wl1251_cmd_set_keys`.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/debugfs.c`
Purpose: debugfs exposure for wl1251 firmware statistics and a few driver TX counters/queue-state values.

Important symbols/configuration: macro families generate many read-only debugfs files over `wl->stats.fw_stats`; `wl1251_debugfs_update_stats()` wakes the device from ELP, refreshes firmware stats at most once per `WL1251_DEBUGFS_STATS_LIFETIME`, and re-sleeps; additional files expose `tx_queue_len`, `tx_queue_status`, `retry_count`, and `excessive_retries`; `wl1251_debugfs_init/exit/reset` manage lifecycle.

Dependencies: debugfs, sk_buff queue helpers, wl1251 power-save wake/sleep helpers, ACX statistics retrieval.

Integration role: operator/developer observability layer for live firmware and queue behavior.

Risks: stats reads take mutex + device wakeup, so debugfs access is not free; file creation/removal is repetitive and macro-driven, which is easy to drift; the root directory uses `KBUILD_MODNAME`, so naming is module-wide rather than per-device.

Study notes: the generated files map directly onto `struct acx_statistics` members from `acx.h`; this file is valuable for understanding which firmware counters the driver considers operationally interesting.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/debugfs.h`
Purpose: public debugfs lifecycle declarations for wl1251.

Important symbols/configuration: `wl1251_debugfs_init`, `wl1251_debugfs_exit`, `wl1251_debugfs_reset`.

Dependencies: `wl1251.h`.

Integration role: simple interface used by wl1251 core init/shutdown/reset paths.

Risks: none beyond standard lifecycle ordering.

Study notes: only meaningful together with `debugfs.c`.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/event.c`
Purpose: mailbox-event handling for wl1251 firmware notifications, especially scan completion, power-save reports, beacon loss, regained BSS, and RSSI threshold events.

Important symbols/configuration: `wl1251_event_process()` masks `events_vector` with inverse `events_mask` and dispatches recognized events; `wl1251_event_scan_complete()` reports hardware scan completion to mac80211 and may restore idle power-save mode; `wl1251_event_ps_report()` retries failed PSM entry up to `WL1251_PSM_ENTRY_RETRIES`; `wl1251_event_wait()` polls mailbox memory for specific event bits; `wl1251_event_unmask()` programs firmware masks through ACX; `wl1251_event_handle()` reads one mailbox, processes it, then ACKs via interrupt trigger.

Dependencies: event mailbox layout/constants from `event.h`, memory/register IO, power-save logic, mac80211/cfg80211 notification APIs.

Integration role: firmware async-event bridge for wl1251, turning mailbox bits into driver state transitions and stack notifications.

Risks: event handling is selective, so unrecognized bits are effectively ignored here; mailbox handling is manual and polling-based in `event_wait`; PS mode retry logic is bounded but stateful; correctness depends on consistent `wl->event_mask`, `wl->scanning`, `wl->psm_requested`, and `wl->vif` state.

Study notes: focus on `events_vector & ~events_mask` and the scan/PS/beacon-loss paths, since those appear to drive the main runtime interactions with mac80211.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/event.h`
Purpose: definitions for wl1251 event mailbox bit assignments, mailbox layout, PS event statuses, and event-handling prototypes.

Important symbols/configuration: the main enum assigns event bits such as `SCAN_COMPLETE_EVENT_ID`, `PS_REPORT_EVENT_ID`, `SYNCHRONIZATION_TIMEOUT_EVENT_ID`, `BSS_LOSE_EVENT_ID`, and RSSI/BT-related events; `struct event_mailbox` is the packed firmware mailbox layout read by `event.c`; PS report status codes are enumerated separately.

Dependencies: standard kernel bit macros and packed types; function prototypes expect `struct wl1251`.

Integration role: firmware ABI description for asynchronous wl1251 events and mailbox parsing.

Risks: mailbox layout is firmware-facing and must stay exact; many events exist but only a subset is acted on in `event.c`.

Study notes: pair this with `event.c` to see which mailbox fields are operationally consumed versus merely defined.
