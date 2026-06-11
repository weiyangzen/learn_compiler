## `sources/bpf-next/drivers/net/wireless/ath/ath12k/testmode.c`
- Purpose: nl80211 testmode entrypoint for ath12k. It parses vendor/testmode netlink attributes, forwards raw or FTM-segmented WMI commands to firmware, and turns firmware testmode/WMI events back into cfg80211 testmode events.
- Important symbols/config: `ath12k_tm_policy` defines accepted attrs; `ATH12K_FTM_SEGHDR_CURRENT_SEQ` and `ATH12K_FTM_SEGHDR_TOTAL_SEGMENTS` decode firmware segment headers; command dispatch happens in `ath12k_tm_cmd()` for `ATH_TM_CMD_WMI`, `ATH_TM_CMD_TESTMODE_START`, `ATH_TM_CMD_GET_VERSION`, and `ATH_TM_CMD_WMI_FTM`.
- Dependencies: cfg80211 testmode skb helpers, netlink attribute parsing, WMI send path (`ath12k_wmi_alloc_skb()`, `ath12k_wmi_cmd_send()`), HW state in `ar->ah->state`, and shared `ab->ftm_event_obj` accumulation buffer.
- Integration role: bridges userspace factory/UTF tooling to ath12k firmware. `ath12k_tm_cmd_testmode_start()` switches hardware state to `ATH12K_HW_STATE_TM`, `ath12k_tm_cmd_process_ftm()` segments outbound UTF payloads, and `ath12k_tm_process_event()` reassembles segmented inbound events before emitting nl80211 replies.
- Risks: segmented receive logic resets only when `current_seq == 0` and then advances by internal `expected_seq`, but it never validates that incoming `current_seq` matches the expected value; malformed or out-of-order segments could silently corrupt the reassembly buffer. `ab->ftm_event_obj` is shared base-wide and only partially protected, so concurrent testmode traffic across radios/MLO paths looks fragile.
- Study notes: `ath12k_tm_get_ar()` currently finds the first radio in `ATH12K_HW_STATE_TM`; `ath12k_tm_cmd()` also carries a visible `TODO` for MLO radio selection, so this code is single-radio oriented even though `ath12k_base` can host multiple pdevs.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/testmode.h`
- Purpose: public declaration layer for testmode support, with compile-time stubs when `CONFIG_NL80211_TESTMODE` is disabled.
- Important symbols/config: exported APIs are `ath12k_tm_wmi_event_unsegmented()`, `ath12k_tm_process_event()`, and `ath12k_tm_cmd()`. The `#ifdef CONFIG_NL80211_TESTMODE` gate defines whether real code or inert inline stubs are compiled.
- Dependencies: `core.h` and `hif.h` for core ath12k types; the event prototype references `struct ath12k_wmi_ftm_event`.
- Integration role: lets the rest of the driver call testmode hooks unconditionally without sprinkling preprocessor guards elsewhere.
- Risks: the disabled-path `ath12k_tm_cmd()` returns `0`, so callers cannot distinguish “feature compiled out” from “success”; that is intentional kernel-style behavior but worth noting during debugging.
- Study notes: this header is the contract boundary; all behavior lives in `testmode.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/thermal.c`
- Purpose: exposes device temperature through hwmon/sysfs and synchronizes a WMI temperature request/response with firmware.
- Important symbols/config: `ath12k_thermal_temp_show()` sends `ath12k_wmi_send_pdev_temperature_cmd()`, waits on `ar->thermal.wmi_sync` up to `ATH12K_THERMAL_SYNC_TIMEOUT_HZ`, and returns millidegrees Celsius via `temp1_input`. `ath12k_thermal_event_temperature()` stores the reading and completes the waiter.
- Dependencies: hwmon registration APIs, sysfs sensor attributes, `guard(wiphy)` serialization, `ar->data_lock`, and firmware temperature event delivery through WMI.
- Integration role: per-radio registration in `ath12k_thermal_register()` attaches `ath12k_hwmon` to each active `wiphy->dev`; unregister tears them down symmetrically.
- Risks: the read path is synchronous and depends on a firmware round-trip; if firmware is slow or stopped, userspace sysfs reads block until timeout. It also requires `ATH12K_HW_STATE_ON`, so it does not support off/on-transition diagnostics.
- Study notes: cleanup logic in `ath12k_thermal_register()` rolls back previously registered radios on partial failure, which matters for multi-radio bring-up.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/thermal.h`
- Purpose: defines thermal state storage and compile-time API surface.
- Important symbols/config: `ATH12K_THERMAL_SYNC_TIMEOUT_HZ`, `struct ath12k_thermal` with `completion wmi_sync`, cached Celsius `temperature`, and `hwmon_dev`; feature gate is `IS_REACHABLE(CONFIG_THERMAL)`.
- Dependencies: relies on `ath12k_base` and `ath12k` from surrounding headers included earlier in the build.
- Integration role: embeds per-radio thermal synchronization state used by the hwmon read path and WMI event handler.
- Risks: note the split between `CONFIG_HWMON` in `thermal.c` and `CONFIG_THERMAL` in this header; registration and prototypes are controlled by slightly different config concepts.
- Study notes: the comment states `temperature` is protected by `data_lock`, matching the implementation.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/trace.c`
- Purpose: tracepoint instantiation unit.
- Important symbols/config: `#define CREATE_TRACE_POINTS` before including `trace.h` causes the actual tracepoint definitions to be emitted once.
- Dependencies: Linux tracepoint machinery and the companion `trace.h`.
- Integration role: provides the compilation unit that materializes ath12k trace events for pktlog, PPDU stats, rx descriptors, and WMI diagnostics.
- Risks: none in logic; it is a standard kernel tracepoint pattern.
- Study notes: all useful schema is in `trace.h`; this file exists only to satisfy tracepoint codegen conventions.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/trace.h`
- Purpose: declares ath12k trace events and provides no-op inline fallbacks when tracing is disabled.
- Important symbols/config: `TRACE_SYSTEM ath12k`; events are `ath12k_htt_pktlog`, `ath12k_htt_ppdu_stats`, `ath12k_htt_rxdesc`, and `ath12k_wmi_diag`. Each event captures device/driver strings plus dynamic payload arrays and some timestamp/MLO metadata.
- Dependencies: Linux `tracepoint.h`, ath12k core structs, and kernel `TRACE_EVENT` infrastructure. Disabled tracing is handled by redefining `TRACE_EVENT` to empty inline wrappers under `!CONFIG_ATH12K_TRACING`.
- Integration role: stable instrumentation boundary for debug and performance analysis without changing fast-path logic.
- Risks: payloads are copied into dynamic arrays sized by runtime `len`, so large trace volumes can be expensive. Also, `ath12k_htt_ppdu_stats` and `ath12k_htt_rxdesc` appear to assign `sync_tstmp_lo_us` from `sync_timestamp_hi_us` and `sync_tstmp_hi_us` from `sync_timestamp_lo_us`, which may be intentional naming drift or a bug worth double-checking.
- Study notes: `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace` are required for out-of-`include/trace/events` local trace headers.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/Makefile`
- Purpose: kbuild manifest for the separate Wi-Fi 7 ath12k module/object set.
- Important symbols/config: builds `ath12k_wifi7.o` when `CONFIG_ATH12K` is enabled; `ahb.o` is added only under `CONFIG_ATH12K_AHB`.
- Dependencies: pulls together bus support (`pci.o`, optional `ahb.o`), WMI/MHI/CE/HAL/DP layers, and per-chip HAL backends (`hal_qcn9274.o`, `hal_wcn7850.o`, `hal_qcc2072.o`).
- Integration role: defines the physical linkage boundary for the Wi-Fi 7-specific implementation split away from the generic ath12k tree.
- Risks: object ordering matters for symbol resolution and init/exit registration, though nothing unusual is visible here.
- Study notes: the explicit Wi-Fi 7 subtree suggests an architecture-specific fork of core datapath/HAL code rather than small per-chip overlays.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/ahb.c`
- Purpose: Wi-Fi 7 AHB-bus probe glue for platform devices matched by DT compatible string.
- Important symbols/config: `ath12k_wifi7_ahb_of_match` maps `qcom,ipq5332-wifi` and `qcom,ipq5424-wifi` to hardware revisions; `ath12k_wifi7_ahb_probe()` sets `userpd_id`, `scm_auth_enabled`, `target_mem_mode`, and `ab->hw_rev`, then calls `ath12k_wifi7_hw_init()`.
- Dependencies: platform bus, OF match data, generic ath12k AHB driver registration (`ath12k_ahb_register_driver()`), and Wi-Fi 7 arch hooks `ath12k_wifi7_arch_init/deinit`.
- Integration role: bus-specific front door for embedded SoCs; it adapts generic `ath12k_base` state to Wi-Fi 7 AHB variants before common hardware init runs.
- Risks: both IPQ5332 and IPQ5424 set `userpd_id = ATH12K_IPQ5332_USERPD_ID`; if distinct IDs are expected, this would be easy to miss. Probe assumes `platform_get_drvdata(pdev)` already contains a valid `ath12k_base`.
- Study notes: the driver object is an ath12k-specific wrapper (`struct ath12k_ahb_driver`), not a raw `platform_driver`, so registration flow lives outside this file.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/ahb.h`
- Purpose: declaration header for Wi-Fi 7 AHB module init/exit.
- Important symbols/config: `ath12k_wifi7_ahb_init()` and `ath12k_wifi7_ahb_exit()`, with stubbed no-op versions when `CONFIG_ATH12K_AHB` is disabled.
- Dependencies: none beyond compile-time config.
- Integration role: lets `wifi7/core.c` call AHB registration conditionally without its own preprocessor guards.
- Risks: none beyond the usual “feature silently absent when config is off.”
- Study notes: this is a small bus-registration boundary, not a hardware API header.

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

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/ce.h`
- Purpose: extern declarations for the Wi-Fi 7 CE topology/config tables.
- Important symbols/config: exposes per-chip target CE configs, service maps, and host CE configs declared in `ce.c`.
- Dependencies: the consumer must know CE struct definitions from parent headers.
- Integration role: the lookup layer for hardware-init code that selects the right CE tables by chip revision.
- Risks: none in this file; correctness depends entirely on the table definitions it exposes.
- Study notes: no helper functions are defined here, only data contracts.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/core.c`
- Purpose: top-level Wi-Fi 7 module initialization and architecture-level DP allocation hooks.
- Important symbols/config: `ath12k_wifi7_arch_init()` allocates `ab->dp` via `ath12k_wifi7_dp_device_alloc()`, `ath12k_wifi7_arch_deinit()` frees it, and module init/exit register both AHB and PCI variants while tolerating one bus family failing.
- Dependencies: Wi-Fi 7 AHB/PCI init APIs, DP allocator, and kernel `module_init/module_exit`.
- Integration role: module entrypoint for the Wi-Fi 7 ath12k split object; it binds bus registration to a Wi-Fi 7-specific datapath object model.
- Risks: init returns success if either AHB or PCI registration succeeds, which is practical but can hide one broken bus path behind warning logs. `ath12k_wifi7_arch_init()` returns `-EINVAL` on alloc failure rather than `-ENOMEM`.
- Study notes: this file is the high-level composition root; it does not perform hardware programming itself.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/core.h`
- Purpose: tiny declaration header for Wi-Fi 7 architecture init/deinit hooks.
- Important symbols/config: `ath12k_wifi7_arch_init()` and `ath12k_wifi7_arch_deinit()`.
- Dependencies: requires `struct ath12k_base` from surrounding includes.
- Integration role: used by bus-specific probe code to hand off into common Wi-Fi 7 datapath allocation logic.
- Risks: none.
- Study notes: this header marks the boundary between bus glue and shared Wi-Fi 7 core.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp.c`
- Purpose: Wi-Fi 7 datapath object creation and the central interrupt/NAPI service routine dispatch for SRNG rings.
- Important symbols/config: `ath12k_wifi7_dp_service_srng()` services TX completions, RX error rings, WBM error rings, RX rings, monitor rings, REO status, and refill work according to `dp->hw_params->ring_mask`. `ath12k_wifi7_dp_arch_ops` wires Wi-Fi 7 implementations into generic DP ops. `ath12k_wifi7_dp_device_alloc()` initializes the `ath12k_dp` object and attaches ops/hal/hw_params.
- Dependencies: generic DP core, Wi-Fi 7 RX/TX/monitor helpers, NAPI, ring-mask metadata from `hw_params`, and common refill helpers.
- Integration role: this is the dispatch shim that lets the generic ath12k runtime call Wi-Fi 7-specific RX/TX/REO/monitor implementations via `dp->ops`.
- Risks: ring service order is fixed and budget is decremented across heterogeneous work; starvation is possible if one ring class consumes budget repeatedly. Several TODOs note unimplemented interrupt classes and pending export cleanup.
- Study notes: monitor ring processing fans out over radios and RXDMA instances using bitmasks; understanding `ring_mask` layout is key to reading the rest of the datapath.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp.h`
- Purpose: Wi-Fi 7 datapath allocation API header.
- Important symbols/config: declares `ath12k_wifi7_dp_device_alloc()` and `ath12k_wifi7_dp_device_free()`.
- Dependencies: includes `../dp_cmn.h` and Wi-Fi 7 `hw.h`; forward-declares `struct ath12k_base` and `struct ath12k_dp`.
- Integration role: used by `wifi7/core.c` to instantiate the arch-specific datapath object.
- Risks: none in the header itself.
- Study notes: this file intentionally keeps the surface small; the main extensibility point is `dp->ops` setup in `dp.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_mon.c`
- Purpose: Wi-Fi 7 monitor-mode/status parsing engine for RX and TX, including PHY TLV parsing, radiotap/EHT metadata construction, and monitor buffer/ring delivery.
- Important symbols/config: major parser entrypoints are `ath12k_wifi7_dp_mon_rx_parse_status_tlv()`, `ath12k_wifi7_dp_mon_tx_parse_mon_status()`, `ath12k_wifi7_dp_mon_srng_process()`, and `ath12k_wifi7_dp_mon_process_ring()`. The file contains extensive HE/EHT/U-SIG/RU parsing helpers, dummy frame generation for TX monitor (`CTS`, `RTS`, QoS null, ACK), and destination/status ring coordination logic.
- Dependencies: HAL TLV schemas, radiotap/EHT bitfield macros, monitor data structs, SKB/DMA/ring helpers, peer lookup, and generic ath12k monitor delivery functions such as `ath12k_dp_mon_update_radiotap()` and `ath12k_dp_mon_rx_deliver_msdu()`.
- Integration role: converts raw monitor/status TLVs from Wi-Fi 7 hardware into mac80211-visible monitor frames and peer statistics. It supports both RXDMA1-enabled paths and legacy destination/status-ring coordination paths.
- Risks: this file is heavy on bitfield decoding and stateful PPDU aggregation, so off-by-one and field-mapping errors are plausible. Visible suspicious spots include:
  - RU index for `ru_start_index_80_3` is read from `rx_usr_info->info2` with a `HAL_RX_USR_INFO3_*` macro, unlike the other 80 MHz segments.
  - `HAL_RX_MPDU_START` case reads `mpdu_start->info1` then extracts `HAL_RX_MPDU_START_INFO2_MPDU_LEN`, suggesting a possible register/field mismatch.
  - `HAL_TX_MPDU_START` allocates `mon_mpdu` into a local variable but does not obviously store it back into `tx_ppdu_info->tx_mon_mpdu`.
- Study notes: this is the densest protocol-decoding file in the subset. A practical reading strategy is: first follow the ring processors, then the TLV switch statements, then the EHT/U-SIG helpers only as needed.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_mon.h`
- Purpose: public monitor-path API for Wi-Fi 7 datapath code.
- Important symbols/config: declares `ath12k_wifi7_dp_mon_process_ring()` and `ath12k_wifi7_dp_mon_tx_parse_mon_status()`.
- Dependencies: `hw.h`, `struct ath12k_dp`, `struct ath12k_pdev_dp`, monitor-mode enum, and monitor data structs from included parent headers.
- Integration role: lets `wifi7/dp.c` and other DP code invoke Wi-Fi 7-specific monitor handlers.
- Risks: none here; all complexity is in `dp_mon.c`.
- Study notes: only RX monitor processing and TX monitor status parsing are exposed.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_rx.c`
- Purpose: Wi-Fi 7 receive datapath implementation, covering normal RX, REO command handling, fragment reassembly/reinjection, error-ring/WBM error handling, monitor-related helpers, and RXDMA ring filter setup.
- Important symbols/config: key entrypoints are `ath12k_wifi7_dp_rx_process()`, `ath12k_wifi7_dp_rx_process_err()`, `ath12k_wifi7_dp_rx_process_wbm_err()`, `ath12k_wifi7_dp_rx_process_reo_status()`, `ath12k_wifi7_dp_rx_assign_reoq()`, and `ath12k_wifi7_dp_reo_cmd_send()`. It also defines REO LUT qref setup/reset, TID queue updates, fragment cleanup/reassembly, null-Q-descriptor handling, and per-chip `ath12k_dp_rxdma_ring_sel_config_*()` helpers.
- Dependencies: generic ath12k RX helpers, HAL desc parsing, peer/TID state, DMA mapping, REO SRNGs, hardware-group multi-device plumbing, mac80211 RX status, timers, and crypto/MIC utilities.
- Integration role: this is the core Wi-Fi 7 RX engine behind the `dp->ops` callbacks. It translates REO destination descriptors into SKBs, performs undecap/crypto bookkeeping, manages REO queue descriptors and commands, and handles exceptional paths that generic code delegates to architecture-specific routines.
- Risks: very stateful code with multiple ownership transitions. Notable visible hazards:
  - `ath12k_wifi7_dp_reo_cmd_send()` can return success without freeing `dp_cmd` until a matching REO status arrives; missing status handling would leak pending commands.
  - Fragment reassembly mixes queue state, timers, saved destination descriptors, and reinjection SRNG writes; any error path inconsistency can leak link descriptors or SKBs.
  - Several manual “retry if HW CC not done” branches imply hardware/software cookie-conversion race handling; this is easy to break during refactors.
- Study notes: the file splits conceptually into five areas: REO queue management, main RX fast path, fragment/error handling, RXDMA filter setup, and REO status completion. Reading it in that order is easier than top-to-bottom.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_rx.h`
- Purpose: declaration header for Wi-Fi 7 RX datapath APIs.
- Important symbols/config: exports fast-path RX handlers, REO queue helpers, RXDMA ring setup helpers, fragment cleanup, qref setup/reset, REO cache flush/update, and MPDU-validity check.
- Dependencies: `../core.h`, `../dp_rx.h`, and Wi-Fi 7 `hal_rx_desc.h`; relies on many ath12k core types being visible.
- Integration role: binds generic datapath/core code to Wi-Fi 7-specific RX and REO implementations.
- Risks: broad surface area means call ordering matters, but that is not expressed in the header.
- Study notes: this header is a useful index to the main responsibilities implemented in `dp_rx.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_tx.c`
- Purpose: Wi-Fi 7 transmit datapath implementation, including TCL descriptor preparation, optional MSDU extension/HTT metadata creation, TX completion processing, and per-vdev bank configuration.
- Important symbols/config: `ath12k_wifi7_dp_tx()` is the send entrypoint; it chooses a TCL ring, fills `struct hal_tx_info`, handles encap-mode transitions, raw/SW-crypto cases, `gsn_valid` multicast metadata, DMA mapping, and ext descriptor allocation. Completion paths are `ath12k_wifi7_dp_tx_completion_handler()`, `ath12k_dp_tx_process_htt_tx_complete()`, and `ath12k_wifi7_dp_tx_complete_msdu()`. `ath12k_wifi7_dp_tx_get_vdev_bank_config()` builds bank config bitfields.
- Dependencies: generic DP TX buffer management, HAL TCL/WBM descriptor formats, peer lookup, vif/link-vif metadata, DMA mapping, mac80211 tx status APIs, and WMI service bits for dB-to-dBm handling.
- Integration role: architecture-specific TX engine behind `dp->ops->tx_get_vdev_bank_config` and the Wi-Fi 7 transmit path. It bridges mac80211 SKBs to TCL hardware rings and translates WBM/TQM/FW completions back to mac80211 status.
- Risks: TX path has many mode-dependent branches:
  - ring retry logic only runs after descriptor acquisition failure and depends on `tcl_ring_retry` support;
  - ext-desc and HTT-metadata decisions differ for raw, native Wi-Fi, ETH-offload, null frames, and SW crypto, so regressions here will be packet-type specific;
  - completion code relies on hardware cookie conversion when `CC_DONE` is set and falls back to SW lookup otherwise.
- Study notes: two completion models exist in one file: firmware-originated HTT completions and TQM-originated WBM completions. Keeping those distinct is important when tracing TX ack/accounting bugs.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_tx.h`
- Purpose: declaration header for Wi-Fi 7 TX datapath APIs.
- Important symbols/config: exports `ath12k_wifi7_dp_tx()`, `ath12k_wifi7_dp_tx_completion_handler()`, and `ath12k_wifi7_dp_tx_get_vdev_bank_config()`.
- Dependencies: ath12k datapath/core types from surrounding includes.
- Integration role: lets generic/core Wi-Fi 7 code call into the architecture-specific TX send/completion/configuration routines.
- Risks: none in the header.
- Study notes: the surface is intentionally narrow compared with RX; most TX specialization is internal to `dp_tx.c`.
