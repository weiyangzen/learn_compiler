## `sources/bpf-next/drivers/net/wireless/ti/wlcore/cmd.c`
- Purpose: implements the wlcore firmware command path plus most role/link/template/key helper commands. It is the driver’s main bridge from Linux/mac80211 state into packed firmware command messages.
- Core flow: `__wlcore_cmd_send()` writes a DMA-safe command buffer to `wl->cmd_box_addr`, triggers firmware via `wl->ops->trigger_cmd()`, polls `REG_INTERRUPT_NO_CLEAR` for `WL1271_ACX_INTR_CMD_COMPLETE`, optionally reads back a response, then ACKs the interrupt. `wlcore_cmd_send_failsafe()` treats unexpected firmware status codes as fatal and queues recovery.
- Important state/symbols: restart guard (`WLCORE_STATE_RESTARTING`), ELP guard (`WL1271_FLAG_IN_ELP`), polling constants, command status validation against `MAX_COMMAND_STATUS`, and recovery hookup via `wl12xx_queue_recovery_work()`.
- Role/link lifecycle: role enable/disable/start/stop functions manage firmware role IDs and host link IDs (`hlid`). `wl12xx_allocate_link()` / `wl12xx_free_link()` update link bitmaps under `wl->wl_lock`, preserve packet/security counters across recovery/resume, and connect link state to TX queue cleanup.
- Template/key handling: template builders create or fetch 802.11 frames from mac80211 (`ieee80211_nullfunc_get`, `ieee80211_probereq_get`, `ieee80211_pspoll_get`) and push them through `CMD_SET_TEMPLATE`. Key setters translate Linux key material to firmware layout, notably swapping TKIP MIC order to match firmware expectations.
- Event/config integration: `wlcore_cmd_wait_for_event_or_timeout()` polls both mailbox event vectors with runtime PM held; regdomain config builds firmware channel bitmaps from `wiphy->bands`; ROC/channel-switch/fwlog/generic-cfg functions route higher-level features into firmware commands.
- Risks: heavy reliance on polling and synchronous command completion; many paths assume caller already serialized broader state; invalid firmware statuses trigger recovery broadly; some commands accept timeouts as benign (`remove_peer`) due to firmware quirks; packed command layout and endian conversions are ABI-sensitive.
- Study notes: follow `wl1271_cmd_send()` first, then trace one role-start path and one template path; the command layer is also where policy leaks in (rate masks, hidden SSID behavior, recovery padding, regdomain filtering).

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/cmd.h`
- Purpose: public command API and firmware command ABI definitions for wlcore. This header defines both callable helpers and the packed wire-format structs/enums sent to firmware.
- Important symbols: `enum wl1271_commands` maps numeric firmware opcodes; `enum cmd_templ` names template slots; `CMD_STATUS_*` enumerates firmware return codes; `WL1271_COMMAND_TIMEOUT` and `WL1271_EVENT_TIMEOUT` set command/event wait bounds.
- ABI details: nearly every firmware-facing struct is `__packed` and little-endian annotated (`__le16`, `__le32`), including `wl1271_cmd_header`, role start/stop, template set, key install, peer add/remove, fwlog config, DFS config, and test/calibration records.
- Integration role: consumers across init, scan, PS, AP/STA role management, and debugfs call the declared helpers here; this file is effectively the shared contract between feature code and `cmd.c`.
- Dependencies: relies on `wlcore.h` for core driver structs/types and Linux wireless headers via included types embedded in structs/macros; several values line up with constants consumed in `cmd.c` and `init.c`.
- Risks/study notes: command IDs and struct field ordering are firmware ABI, so typos or layout drift are high risk. The visible typo `CMD_STOP_CHANNEL_SWICTH` is stable ABI naming in code, so it must remain consistent unless all call sites and firmware expectations change.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/conf.h`
- Purpose: defines the driver/firmware configuration schema (`struct wlcore_conf`) and many rate, TX/RX, power-save, scan, coexistence, and recovery constants used throughout wlcore.
- Important configuration domains: rate bitmasks/indexes, RX thresholds/timeouts, TX rate classes and AC/TID config, connection monitoring/beacon filtering, PM/roam/scan/sched-scan settings, HT BA settings, memory sizing, fwlog, hangover, and recovery policy.
- Integration role: runtime code reads this structure from `wl->conf` to program ACX/command settings. Examples visible in this subset include AP aging/template retry limits, scan split timeout, dynamic PS timeout, fwlog output, beacon/DTIM behavior, and rate masks.
- ABI/schema details: `wlcore_conf_header` carries magic/version/checksum; `WLCORE_CONF_VERSION`, `WLCORE_CONF_MASK`, and `WLCORE_CONF_SIZE` define versioning/size expectations for serialized config files.
- Dependencies: used heavily by `cmd.c`, `debugfs.c`, and `init.c`; TX rate macros such as `CONF_TX_ENABLED_RATES`, `CONF_TX_MCS_RATES`, `CONF_TX_CCK_RATES`, and `CONF_TX_OFDM_RATES` directly shape firmware command payloads.
- Risks: many fields are range-sensitive and only lightly validated at write sites; packed on-disk/in-memory schema means version mismatches can corrupt interpretation; some rate index aliases intentionally overlap for MIMO/40 MHz cases and are easy to misuse.
- Study notes: focus on `conf_tx_settings`, `conf_conn_settings`, `conf_scan_settings`, and `conf_fwlog` first since those visibly drive command/init/debugfs behavior here.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/debug.h`
- Purpose: centralized logging and debug-mask definitions for wlcore.
- Important symbols: `DEBUG_*` bitmask categories, global `wl12xx_debug_level`, and helper macros `wl1271_error`, `wl1271_warning`, `wl1271_info`, `wl1271_debug`, `wl1271_dump`, `wl1271_dump_ascii`.
- Integration role: all visible `.c` files use these macros for tracepoints, error reporting, and bounded hex dumps. Categories like `DEBUG_CMD`, `DEBUG_EVENT`, `DEBUG_IO`, `DEBUG_AP`, and `DEBUG_SCAN` mirror major driver subsystems.
- Dependencies: uses kernel printk/dynamic-debug infrastructure; `wl1271_debug()` switches implementation based on `CONFIG_DYNAMIC_DEBUG`.
- Risks: debug output volume can be large; dumps are truncated to `DEBUG_DUMP_LIMIT` but may still expose keying/firmware state when `DEBUG_CRYPT` is enabled.
- Study notes: the debug categories are a useful map of subsystem boundaries in the rest of wlcore.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/debugfs.c`
- Purpose: exposes runtime observability and a limited set of mutable controls through debugfs, including stats, power-save knobs, RX streaming, fw logging, recovery triggering, and raw device memory access.
- Core helpers: `wl1271_format_buffer()` standardizes small text reads; `wl1271_debugfs_update_stats()` refreshes firmware stats under mutex and runtime PM with a 1 second cache lifetime.
- Important controls: macros generate writable config files for RX IRQ thresholds/timeouts; dedicated handlers manage `dynamic_ps_timeout`, `forced_ps`, beacon/DTIM intervals, split scan timeout, sleep authorization, beacon filtering, and fw logger output. Many writes update `wl->conf` and sometimes immediately reprogram firmware.
- State introspection: `driver_state_read()` and `vifs_state_read()` dump selected `wl`/`wlvif` fields, which is valuable for studying role/link/rate/queue state without tracing every call path.
- Device-memory tooling: `dev_mem_read`/`dev_mem_write` temporarily replace the active address partition, perform aligned raw access, then restore the old partition. This is powerful low-level tooling tightly coupled to `io.c` partitioning.
- Dependencies: relies on `debugfs.h` macros, `pm_runtime`, `acx` helpers, `ps` helpers, TX queue helpers, and `wlcore_debugfs_init()` for chip-specific additions.
- Risks: debugfs writes mutate live driver/firmware state with minimal policy checks; some settings only take effect on later state transitions while others reconfigure immediately; raw memory access can inspect or alter crashed/active firmware memory and depends on alignment/partition correctness.
- Study notes: the debugfs file set is also a good index of which `wl->conf` fields are operationally important enough to tweak live.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/debugfs.h`
- Purpose: declares debugfs lifecycle helpers and defines macros that generate common debugfs file operations.
- Important symbols: `wl1271_debugfs_init/exit/reset/update_stats`, `DEBUGFS_FORMAT_BUFFER_SIZE`, `DEBUGFS_READONLY_FILE`, `DEBUGFS_ADD`, `DEBUGFS_ADD_PREFIX`, and firmware-stats helper macros.
- Integration role: `debugfs.c` uses these macros to reduce boilerplate for simple read-only files and per-stat accessors; other chip-specific code can reuse the same patterns.
- Dependencies: requires `wlcore.h` for `struct wl1271`; macro bodies depend on kernel debugfs/simple file helpers and `wl1271_format_buffer()`.
- Risks/study notes: permissions in `DEBUGFS_ADD`/`DEBUGFS_ADD_PREFIX` are hardcoded as `0400`, but write handlers still exist for many files because `file_operations` include `.write`; the actual accessibility depends on how debugfs honors mode bits, so both mode and ops matter when auditing exposure.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/event.c`
- Purpose: handles firmware-originated events and translates them into driver/mac80211 actions.
- Core mailbox path: `wl1271_event_handle()` reads the selected mailbox buffer via `wlcore_read()`, delegates event decoding to `wl->ops->process_mailbox_events()`, then ACKs through `wl->ops->ack_event()`. `wl1271_event_unmask()` programs the firmware event mask via ACX.
- Important event handlers: fw logger extraction from an SDIO ring buffer, RSSI trigger notifications, BA RX constraint updates, channel-switch completion, dummy TX packet handling, max-TX-failure/inactive-sta disconnect reporting, ROC completion, and beacon-loss handling with delayed connection-loss work.
- Dependencies: strongly tied to mac80211 notification APIs (`ieee80211_cqm_rssi_notify`, `ieee80211_sched_scan_stopped`, `ieee80211_chswitch_done`, `ieee80211_csa_finish`, `ieee80211_report_low_ack`, `ieee80211_ready_on_channel`, `ieee80211_connection_loss`) and to per-chip ops for mailbox processing.
- Integration role: command paths in `cmd.c` sometimes wait for event completion (`remove_peer`, DFS config), and init code unmasks events based on STA/AP mode. This file is the asynchronous counterpart to the synchronous command layer.
- Risks: firmware logger logic assumes specific WL18xx buffer layout/addresses and validates only some bounds; event handling mutates vif/link flags and workqueues, so ordering with role teardown/recovery is delicate; some behaviors intentionally tolerate firmware bugs.
- Study notes: pair this file with `event.h` enums and with any chip-specific mailbox decoder to understand which raw bits eventually call these handlers.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/event.h`
- Purpose: declares event IDs, wait-event enums, fw logger mailbox layout, and public event helper prototypes.
- Important symbols: `RSSI_SNR_TRIGGER_*_EVENT_ID`, `EVENT_MBOX_ALL_EVENT_ID`, `enum wlcore_wait_event` for completion waits, `EVENT_ENTER_POWER_SAVE_*`, `NUM_OF_RSSI_SNR_TRIGGERS`, and packed `struct fw_logger_information`.
- Integration role: `cmd.c` uses the wait-event enum indirectly through `wl->ops->wait_for_event()`, while `event.c` implements most declared handlers.
- ABI relevance: `fw_logger_information` is part of a firmware-shared memory layout consumed directly by `wlcore_event_fw_logger()`.
- Risks/study notes: event bit enums here are only a subset; the actual mailbox decoder lives elsewhere, so this header is the stable public surface rather than the full decode map.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/hw_ops.h`
- Purpose: wraps optional or mandatory chip-specific operations behind inline helpers, normalizing access to `wl->ops`.
- Important symbols: wrappers for TX block accounting, RX alignment/length parsing, VIF init, firmware-status conversion, AP/STA rate-mask helpers, checksum handling, key programming, BA/radar/DFS/smart-config operations, debugfs init, address conversion, and more.
- Integration role: visible code uses these helpers to keep generic wlcore code chip-agnostic, for example `wlcore_hw_sta_get_ap_rate_mask()` and `wlcore_hw_ap_get_mimo_wide_rate_mask()` in command/init paths, `wlcore_debugfs_init()` in debugfs init, and `wlcore_hw_ap_sleep()` / `wlcore_hw_init_vif()` during initialization.
- Dependency model: some ops are mandatory and enforce `BUG_ON` if missing; others are optional and return defaults such as `0`, `false`, or `-EINVAL`.
- Risks: correctness depends on each chip backend filling `wl->ops` consistently; `BUG_ON` makes missing mandatory ops fatal rather than recoverable.
- Study notes: this file is the boundary between generic wlcore and wl12xx/wl18xx backends; reading which wrappers are mandatory is a quick way to see hardware variation points.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/ini.h`
- Purpose: defines packed INI/NVS calibration/configuration file layouts for wl1271/wl128x family devices.
- Important content: general platform parameters, 2.4/5 GHz static radio params, FEM-specific dynamic radio params, smart-reflex arrays, per-rate/per-channel power limits, insertion-loss data, and full `wl1271_nvs_file` / `wl128x_nvs_file` container layouts.
- ABI/schema role: this is binary tooling–relevant format definition. Field sizes, ordering, padding bytes, FEM module mapping macros, and fixed section sizes such as `WL1271_INI_NVS_SECTION_SIZE` and `WL1271_INI_LEGACY_NVS_FILE_SIZE` matter for parsing and generation.
- Dependencies: not referenced by the visible `.c` files here, but clearly intended for firmware calibration/NVS loading code elsewhere in wlcore/wl12xx.
- Risks: tightly packed vendor calibration schema with model-specific divergence; confusingly similar wl1271 vs wl128x structs and FEM entry remapping (`WL12XX_FEM_TO_NVS_ENTRY`) make tooling easy to get wrong.
- Study notes: treat this as an external binary contract. Any serializer/deserializer must honor `__packed`, explicit padding bytes, and the “NVS section must be first” rule.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/init.c`
- Purpose: orchestrates firmware/hardware initialization and per-vif mode-specific setup after boot.
- Global init flow: `wl1271_hw_init()` calls chip `hw_init`, reserves template memory, configures firmware memory, fw logger, regdomain, coexistence/PTA, RX/TX/PM/hangover settings, then enables the data path. On late failure it frees `wl->target_mem_map`.
- Template setup: `wl1271_init_templates_config()` pre-allocates firmware template slots, often with large empty payloads to reserve memory. This directly depends on `CMD_SET_TEMPLATE` behavior from `cmd.c`.
- Per-role init: STA paths configure PS, FM coexistence, rate policies, beacon filtering, connection monitoring, beacon/broadcast handling, and signal averaging. AP paths configure rate policies, AP sleep, retry/tx power, optional radar debug, then build AP deauth/null/qos-null templates.
- Per-vif integration: `wl1271_init_vif_specific()` also handles first-AP/first-STA sleep authorization policy, unmasking AP events, default AC/TID setup from `wl->conf.tx`, hardware encryption config, BA policy setup, and chip-specific `init_vif`.
- Dependencies: heavy use of ACX helpers, command helpers, config constants from `conf.h`, and hardware-ops wrappers. Visible logic assumes `wl->conf` has already been loaded and validated elsewhere.
- Risks: initialization order is important because many later steps assume firmware memory/template/rate-policy resources already exist; AP/STA branching mixes power-management and event-mask side effects with role setup; error unwinding is partial and mostly focuses on `target_mem_map`.
- Study notes: `wl1271_hw_init()` is the best top-level map of what wlcore considers required before normal traffic can start; then read `wl1271_init_vif_specific()` to understand how a new interface becomes operational.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/init.h`
- Purpose: public declarations for initialization helpers implemented in `init.c` and related files.
- Important symbols: `wl1271_hw_init`, `wl1271_init_vif_specific`, `wl1271_init_templates_config`, `wl1271_init_pta`, `wl1271_init_energy_detection`, `wl1271_init_ap_rates`, `wl1271_ap_init_templates`, and `wl1271_sta_hw_init`.
- Integration role: gives other wlcore source files a stable init API surface without exposing internal static helpers.
- Dependencies: includes `wlcore.h` for shared core types.
- Study notes: useful as a compact index of the init entry points worth tracing in `init.c`.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/io.c`
- Purpose: implements bus-independent interrupt control, address translation, partition programming, and low-level interface init/reset helpers.
- Important functions: `wl1271_set_block_size()` negotiates bus block size if supported; interrupt wrappers call kernel IRQ primitives; `wlcore_translate_addr()` maps virtual driver address regions (`mem`, `reg`, `mem2`, `mem3`) into physical device offsets inside the currently programmed partition set.
- Partition programming: `wlcore_set_partition()` writes partition start/size registers and stores the active mapping in `wl->curr_part`. The comment explains the virtual-to-physical window model and notes WL18xx register reuse around PART3/logger support.
- Integration role: every higher-level `wlcore_read`/`wlcore_write` in `io.h`, plus debugfs raw memory access and command/event mailbox I/O, depends on this translation and partition state being correct.
- Dependencies: uses `wl->if_ops` for bus-specific operations and raw register writes; debug output is under `DEBUG_IO`.
- Risks: bad partition state breaks all translated accesses; the PART3 comment shows chip-family-specific register aliasing that is easy to misunderstand; translation out of range warns and returns `0`, which can turn logic bugs into accesses at address zero.
- Study notes: pair the large comment with `io.h` helpers; this is the core abstraction that lets generic code ignore chip memory remapping.

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/io.h`
- Purpose: declares low-level I/O interfaces and defines the inline translated/raw read/write helpers that almost all wlcore hardware access goes through.
- Important symbols: partition register addresses, access range constants, interrupt-control prototypes, and the layered helpers `wlcore_raw_*`, `wlcore_*`, `wlcore_read_reg/write_reg`, `wlcore_read_hwaddr`, plus power control wrappers.
- Safety behavior: raw helpers refuse access after `WL1271_FLAG_IO_FAILED` and warn on most access while `WL1271_FLAG_IN_ELP` is set, except for `HW_ACCESS_ELP_CTRL_REG`. On bus errors they set the sticky `WL1271_FLAG_IO_FAILED` unless the device is already off.
- Integration role: command send/receive, event mailbox reads, debugfs memory access, and partition programming all funnel through these helpers. The helpers also centralize endian conversion for 32-bit register accesses.
- Dependencies: relies on `wl->if_ops` for actual bus transfers and on `wl->ops->convert_hwaddr()` for firmware-internal address conversion.
- Risks: these are hot-path primitives with sticky failure semantics, so one transport error can poison future I/O until recovery; the ELP constraint is strict and easy to violate in new code; power helpers only mirror interface callbacks and flag bits, not higher-level state transitions.
- Study notes: understand the difference between raw, translated, register-table, and firmware-hwaddr helpers; much of wlcore’s layering becomes clearer once these access tiers are separated.
