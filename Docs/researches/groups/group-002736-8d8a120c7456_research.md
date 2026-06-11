## `sources/bpf-next/drivers/net/wireless/ath/ath11k/rx_desc.h`
Purpose: hardware-facing RX descriptor definitions for ath11k. This header describes the binary/TLV layout the driver expects from RXDMA/REO/OLE/crypto across multiple chip families.

- Important symbols/config:
  - Enums classify RX filter reason, SW frame group, decap type, decrypt status, PHY/MSDU metadata, and RXDMA destination rings.
  - Large `#define` set uses `BIT()`/`GENMASK()` to name exact bitfields in descriptor words such as `RX_ATTENTION_INFO1_*`, `RX_MPDU_START_INFO*`, `RX_MSDU_START_INFO*`, `RX_MSDU_END_INFO*`, `RX_MPDU_END_INFO1_*`.
  - `__packed` structs define wire layouts: `rx_attention`, per-SoC `rx_mpdu_start_*`, `rx_msdu_start_*`, `rx_msdu_end_*`, `rx_mpdu_end`, and full `hal_rx_desc_*`.
  - Top-level `struct hal_rx_desc` is a union of `ipq8074`, `qcn9074`, and `wcn6855` layouts.
  - Padding constants and `HAL_RX_DESC_HDR_STATUS_LEN` are layout-critical.
  - RU allocation constants at end appear to support HE/OFDMA resource unit interpretation.
- Dependencies:
  - Linux integer/endian types (`__le16`, `__le32`), `ETH_ALEN`, and common bitfield macros.
  - Implicitly consumed by RX-path code that decodes descriptor words with `FIELD_GET`.
- Integration role:
  - This is an ABI contract between firmware/hardware and the driver. RX processing, packet classification, decap, checksum handling, monitor mode, and telemetry all depend on these exact offsets and meanings.
  - Multi-SoC variants show that descriptor ordering differs by hardware revision even when semantic fields are similar.
- Risks:
  - Any field reorder, packing change, or wrong variant selection will corrupt RX parsing.
  - Many fields are duplicated under different info-word numbers across SoCs; easy to misapply masks between `ipq8074`, `qcn9074`, and `wcn6855`.
  - Endianness matters everywhere; these structs should only be interpreted with explicit `__leXX_to_cpu`.
  - The header has several spelling inconsistencies (`FITLER`, `UPDED`, `DECASULATED` in comments/macros); harmless alone, but they increase search/use mistakes.
- Study notes:
  - Read this as a bitfield map, not business logic.
  - Group the file mentally into `attention`, `mpdu_start`, `msdu_start`, `msdu_end`, `mpdu_end`, and final full-descriptor assembly.
  - The comments are unusually rich and effectively document the RX hardware state machine.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/spectral.c`
Purpose: runtime support for ath11k spectral scanning, including WMI configuration/triggering, direct-buffer ring setup, TLV parsing, FFT sample extraction, and debugfs/relay exposure.

- Important symbols/config:
  - Constants bound sample sizes and parsing expectations: `ATH11K_SPECTRAL_*`, TLV tags/signature, min/max bins, timeout, relay buffer sizing.
  - `create_buf_file_handler`/`remove_buf_file_handler` bridge relayfs to debugfs.
  - `ath11k_spectral_scan_config()` programs WMI spectral parameters and tracks mode/count/FFT size.
  - `ath11k_spectral_scan_trigger()` issues clear+trigger WMI enable commands.
  - Debugfs handlers expose `spectral_scan_ctl`, `spectral_count`, and `spectral_bins`.
  - `ath11k_spectral_pull_summary()` and `_pull_search()` decode firmware TLVs into driver-local reports.
  - `ath11k_spectral_process_data()` is the core direct-buffer callback; it validates TLVs, handles the summary/search pairing, and emits `fft_sample_ath11k` samples through relayfs.
  - `ath11k_spectral_process_fft()` computes bin counts from hardware parameters, handles 160 MHz fragmentation, fills sample metadata, and parses FFT bins.
- Dependencies:
  - Uses relayfs/debugfs, WMI control path, direct buffer ring helpers (`ath11k_dbring_*`), and hardware capability fields under `ab->hw_params.spectral`.
  - Depends on `struct ath11k`, `struct ath11k_vif`, and DMA metadata from firmware.
- Integration role:
  - Sits between firmware spectral DMA events and userspace tools reading relayfs/debugfs.
  - Hooks into per-radio init/deinit and VIF lifecycle (`ath11k_spectral_vif_stop()`).
  - Uses `conf_mutex` for configuration state and `spectral.lock` for fast-path sample parsing/state.
- Risks:
  - Format handling is hardware-parameter driven; wrong `fft_sz`, `fft_hdr_len`, or padding values will mis-parse the stream.
  - `ath11k_spectral_process_data()` assumes summary arrives before search FFT; malformed or reordered buffers could produce stale `summ_rpt`.
  - 160 MHz fragmentation toggles `is_primary`; missing or dropped paired reports could desynchronize primary/secondary frequency assignment.
  - Several paths reject invalid bin counts and bad signatures, so firmware quirks can cause silent drops beyond warnings.
- Study notes:
  - Start from `ath11k_spectral_init()` and `ath11k_spectral_ring_alloc()` to see setup, then trace `ath11k_spectral_process_data()` for the data path.
  - The debugfs control path is simple but important: mode changes reprogram WMI state before manual triggers.
  - The code includes an explicit workaround for a summary TLV length hardware bug.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/spectral.h`
Purpose: public interface and per-radio state container for the spectral subsystem.

- Important symbols/config:
  - `enum ath11k_spectral_mode` defines disabled, background, and manual operation.
  - `struct ath11k_spectral` stores the direct buffer ring, relay/debugfs handles, mode/count/FFT size, and state flags `enabled`/`is_primary`.
  - `#ifdef CONFIG_ATH11K_SPECTRAL` exposes real APIs or inline no-op stubs.
- Dependencies:
  - Includes shared spectral sample definitions from `../spectral_common.h` and ring machinery from `dbring.h`.
  - Depends on kernel relayfs/debugfs types via members, though those headers are not included here directly.
- Integration role:
  - Embedded in `struct ath11k` and used by init/deinit, VIF stop, and data-path code in `spectral.c`.
  - Build-time feature gate keeps callers simple by always providing symbols.
- Risks:
  - `enabled` is documented as protected by `lock`, but `mode`, `count`, and `fft_size` are also mutated across paths; callers must honor the locking discipline established in `spectral.c`.
  - Stubbed-out behavior under disabled config returns success/NULL, so callers must tolerate feature absence.
- Study notes:
  - This header is small; most semantics live in `spectral.c`.
  - The key thing to remember is the split between config mutex for control paths and spinlock for active spectral state.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/testmode.c`
Purpose: nl80211 testmode support for ath11k, including version reporting, raw WMI command injection, FTM-mode startup, and segmented/unsegmented firmware event forwarding to userspace.

- Important symbols/config:
  - `ath11k_tm_policy` defines accepted netlink attrs: command, binary data, WMI command id, and version fields.
  - `ath11k_tm_get_ar()` finds the radio currently in `ATH11K_STATE_FTM`.
  - `ath11k_tm_wmi_event_unsegmented()` forwards plain WMI events as testmode events.
  - `ath11k_tm_process_event()` reassembles segmented FTM event payloads into `ab->testmode.eventdata`, keyed by segment sequence info in `wmi_ftm_seg_hdr`.
  - `ath11k_tm_wmi_event_segmented()` TLV-parses firmware payloads before reassembly.
  - Command handlers:
    - `ath11k_tm_cmd_get_version()`
    - `ath11k_tm_cmd_testmode_start()`
    - `ath11k_tm_cmd_wmi()` for direct WMI injection, with pdev/vdev id patching based on TLV tag and firmware mode
    - `ath11k_tm_cmd_wmi_ftm()` for segmented UTF/FTM WMI transport using `WMI_PDEV_UTF_CMDID`
  - `ath11k_tm_cmd()` is the netlink dispatch entrypoint.
- Dependencies:
  - cfg80211 testmode skb helpers, netlink/NLA parsing, WMI command transport, testmode-specific structs from `../testmode_i.h`, and driver state in `core.h`.
- Integration role:
  - Acts as a privileged diagnostic/control path between userspace tools and firmware.
  - Bridges both directions: userspace command injection and firmware event extraction/reassembly.
  - Uses `ar->state == ATH11K_STATE_FTM` as the gating condition for test firmware mode.
- Risks:
  - Reassembly tracks `expected_seq` and `data_pos`, but visible code does not verify incoming `current_seq` matches `expected_seq`; out-of-order or missing segments could corrupt aggregation.
  - `ath11k_tm_cmd_wmi()` rewrites ids inside caller-provided binary TLV payloads; malformed payloads or unexpected tags can break commands silently.
  - `ath11k_tm_cmd_testmode_start()` allocates `ab->testmode.eventdata` but visible code does not show corresponding free here; lifetime is elsewhere.
  - Event buffer bounds are checked, but the logic trusts firmware-supplied segment metadata heavily.
- Study notes:
  - Read this alongside `testmode_i.h` and WMI TLV definitions for full message format context.
  - There are two distinct modes: generic testmode WMI passthrough and segmented FTM/UTF transport.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/testmode.h`
Purpose: small feature-gated declaration header for ath11k testmode support.

- Important symbols/config:
  - Under `CONFIG_NL80211_TESTMODE`, exports `ath11k_tm_wmi_event()` and `ath11k_tm_cmd()`.
  - Otherwise provides inline no-op stubs returning success/doing nothing.
- Dependencies:
  - Includes `core.h` for driver types.
- Integration role:
  - Lets the rest of the driver call testmode hooks unconditionally while keeping compilation optional.
- Risks:
  - The stubbed `ath11k_tm_cmd()` returns `0`, so callers must not treat success as proof the feature exists unless Kconfig guarantees it.
- Study notes:
  - This is a conventional Linux optional-feature header; all real behavior is in `testmode.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/thermal.c`
Purpose: thermal integration for ath11k via Linux thermal cooling devices and hwmon/sysfs temperature reporting, with WMI-backed sensor reads and firmware throttling control.

- Important symbols/config:
  - Cooling ops:
    - `ath11k_thermal_get_max_throttle_state()`
    - `ath11k_thermal_get_cur_throttle_state()`
    - `ath11k_thermal_set_cur_throttle_state()`
  - `ath11k_thermal_show_temp()` issues a WMI temperature command, waits on `thermal.wmi_sync`, and reports millidegrees C through hwmon.
  - `ath11k_thermal_event_temperature()` is the async event completion path updating cached temperature and completing the wait.
  - `ath11k_thermal_set_throttling()` builds `thermal_mitigation_params` and sends firmware mitigation settings.
  - `ath11k_thermal_register()` registers one cooling device per radio, adds a `cooling_device` sysfs symlink, and optionally registers hwmon groups.
  - `ath11k_thermal_unregister()` unwinds cooling device registration and symlink creation.
- Dependencies:
  - Linux thermal core, hwmon, sysfs, completions, and ath11k WMI command/event plumbing.
  - Uses `conf_mutex` and `data_lock` for state synchronization.
- Integration role:
  - Exposes the WLAN device as a thermal cooling participant and as a temperature sensor.
  - Couples userspace/kernel thermal framework actions to firmware duty-cycle throttling.
- Risks:
  - `ath11k_thermal_show_temp()` depends on an async firmware event; if firmware is hung or crash-flushing, reads fail or time out.
  - Registration path returns early when `CONFIG_HWMON` is unreachable, potentially after some radios were already processed; cleanup correctness depends on caller sequencing.
  - `ath11k_thermal_unregister()` assumes `ar->thermal.cdev` is valid for registered radios.
- Study notes:
  - The temperature path is request/response, not direct register access.
  - Throttle “state” is effectively used as a duty-cycle percentage capped by `ATH11K_THERMAL_THROTTLE_MAX`.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/thermal.h`
Purpose: thermal constants, per-radio thermal state, and feature-gated API declarations.

- Important symbols/config:
  - Threshold and timeout constants such as `ATH11K_THERMAL_TEMP_LOW_MARK`, `ATH11K_THERMAL_TEMP_HIGH_MARK`, `ATH11K_THERMAL_THROTTLE_MAX`, and `ATH11K_THERMAL_SYNC_TIMEOUT_HZ`.
  - `struct ath11k_thermal` stores the thermal cooling device, completion for WMI sync, current throttle state, and last temperature.
  - Under `IS_REACHABLE(CONFIG_THERMAL)`, declares register/unregister/set/event APIs; otherwise provides inline stubs.
- Dependencies:
  - Requires thermal types and `struct ath11k`/`struct ath11k_base` from surrounding driver headers.
- Integration role:
  - Shared state contract between WMI event handling, thermal framework callbacks, and registration code in `thermal.c`.
- Risks:
  - Comments document lock ownership (`conf_mutex` vs `data_lock`); violating that split would create stale readings or throttle races.
- Study notes:
  - Small header; the most important detail is that temperature is cached in whole Celsius and converted to millidegrees only at sysfs output.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/trace.c`
Purpose: tracepoint definition unit for ath11k.

- Important symbols/config:
  - Defines `CREATE_TRACE_POINTS` before including `trace.h`, causing actual tracepoint instances to be emitted here.
  - Exports `__tracepoint_ath11k_log_dbg` for external module visibility.
- Dependencies:
  - Linux trace/export/module infrastructure and the tracepoint declarations in `trace.h`.
- Integration role:
  - Provides the single compilation unit that materializes ath11k trace events.
- Risks:
  - Very little logic here; correctness depends almost entirely on `trace.h` and build integration.
- Study notes:
  - Standard Linux tracepoint pattern: declarations in header, `CREATE_TRACE_POINTS` in one `.c`.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/trace.h`
Purpose: ath11k tracepoint declarations for packet logs, RX descriptors, WMI traffic, diagnostics, power-save timing, and formatted driver logs.

- Important symbols/config:
  - When `CONFIG_ATH11K_TRACING` is off, `TRACE_EVENT`/`DEFINE_EVENT` are redefined to no-op inline functions so callers compile away cleanly.
  - `TRACE_SYSTEM` is `ath11k`; `ATH11K_MSG_MAX` limits formatted debug message size to 400.
  - Declares trace events:
    - `ath11k_htt_pktlog`
    - `ath11k_htt_ppdu_stats`
    - `ath11k_htt_rxdesc`
    - `ath11k_wmi_cmd`
    - `ath11k_wmi_event`
    - `ath11k_log_dbg`
    - `ath11k_log_dbg_dump`
    - `ath11k_wmi_diag`
    - `ath11k_ps_timekeeper`
  - `DECLARE_EVENT_CLASS(ath11k_log_event)` plus `DEFINE_EVENT` instances for error/warn/info formatted logs.
  - Ends with `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` and `#include <trace/define_trace.h>`, the standard Linux generation mechanism.
- Dependencies:
  - Linux tracepoint framework, `core.h`, and runtime helpers like `dev_name`, `dev_driver_string`, `memcpy`, and `vsnprintf`.
- Integration role:
  - Gives structured observability for firmware messages, packet metadata, and internal logging without hardwiring everything to printk.
  - Dynamic arrays allow binary payload capture for userspace tracing tools.
- Risks:
  - Payload-copying tracepoints can carry significant data volume; enabling them in hot paths may be expensive.
  - `ath11k_log_dbg` truncation is guarded only by `WARN_ON_ONCE` if `vsnprintf` exceeds `ATH11K_MSG_MAX`; long messages lose data.
  - Trace schema changes affect userspace tooling that parses event fields.
- Study notes:
  - Focus on `TP_PROTO`, `TP_STRUCT__entry`, and `TP_fast_assign` to understand exactly what each tracepoint preserves.
  - The no-op macro fallback is important for understanding why call sites need no `#ifdef` guards.
