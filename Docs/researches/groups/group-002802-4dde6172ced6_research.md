## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/dev.h`

Purpose: central DVM private header for runtime driver state, per-context/per-station data, calibration data, and device-family config hooks. It is the state contract shared across the DVM implementation; `commands.h` is explicitly reserved for firmware API structs.

Important symbols/configuration:
- Core thresholds/constants: CT-kill temperatures, RTS/MPDU sizing, default beacon/retry limits, noise placeholder `IWL_NOISE_MEAS_NOT_AVAILABLE`, continuous trace period, BT coupling threshold, reload timing limits.
- Aggregation state machine: `enum iwl_agg_state`, `struct iwl_ht_agg`, `struct iwl_tid_data`.
- Per-mac80211 private storage: `struct iwl_station_priv`, `struct iwl_vif_priv`.
- RXON/context model: `enum iwl_rxon_context_id`, `struct iwl_rxon_context`; tracks active/staging RXON images, QoS, WEP keys, HT state, queue/fifo mappings.
- Device/family config indirection: `struct iwl_hw_params`, `struct iwl_dvm_bt_params`, `struct iwl_dvm_cfg` with hooks like `set_hw_params`, `set_channel_switch`, `nic_config`, `temperature`.
- Main driver object: `struct iwl_priv` contains transport/fw pointers, queues, handlers, scan state, calibration/thermal/BT/WoWLAN state, work items, timers, statistics, NVM data, and firmware event pointers.

Dependencies:
- Linux core/mac80211 types plus many local Intel headers: transport (`iwl-trans.h`), NVM/debug/hardware defs, fw image/notification wait, power/LED/rate-scaling/thermal-throttle modules.
- Inline helpers depend on `struct ieee80211_vif`, RXON flag definitions, and bitmaps.

Integration role:
- Defines the ABI between most DVM `.c` files. `iwl_priv` and `iwl_rxon_context` are the backbone for mac80211 ops, scan/power/BT/thermal handling, firmware command submission, and restart flows.
- Mac80211 private area sizing in `mac80211.c` must match `struct iwl_station_priv` / `struct iwl_vif_priv`.

Risks:
- Extremely stateful; many fields have locking assumptions (`sta_lock`, `mutex`, RCU, atomics) that are only partially documented here.
- `const struct iwl_rxon_cmd active` is intentionally mutated via cast elsewhere; that pattern is fragile.
- Large shared struct raises restart/resume consistency risk if a field is missed during teardown/reinit.

Study notes:
- Read this first when tracing any DVM path; nearly every module mutates `iwl_priv`.
- Follow `contexts[]`, `stations[]`, `tid_data[][]`, work structs, and status bits to understand lifetime and concurrency.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/devices.c`

Purpose: device-family specific configuration table and helper logic for DVM-era Intel wireless chipsets (1000/2000/5000/6000 families).

Important symbols/configuration:
- Thermal threshold helpers per family: `iwl1000_set_ct_threshold`, `iwl2000_set_ct_threshold`, `iwl5150_set_ct_threshold`, `iwl6000_set_ct_threshold`.
- NIC config hooks: `iwl1000_nic_config`, `iwl2000_nic_config`, `iwl6000_nic_config`; they program family-specific CSR/PRPH bits.
- Beacon-time math for channel switching: `iwl_beacon_time_mask_low/high`, `iwl_usecs_to_beacons`, `iwl_add_beacon_time`.
- Family sensitivity tables: `iwl1000_sensitivity`, `iwl2000_sensitivity`, `iwl5000_sensitivity`, `iwl5150_sensitivity`, `iwl6000_sensitivity`.
- 5150-specific temp calibration: `iwl_temp_calib_to_offset`, `iwl5150_temperature`.
- Channel switch implementations: `iwl5000_hw_channel_switch`, `iwl6000_hw_channel_switch`.
- Exported per-family configs: `iwl_dvm_*_cfg` objects populate `struct iwl_dvm_cfg`.

Dependencies:
- Depends on `dev.h` data model, firmware command IDs/structs from `commands.h`, and transport register helpers from `iwl-io.h`/`iwl-prph.h`.
- Uses NVM calibration fields (`priv->nvm_data`) and mac80211 CSA input (`ieee80211_channel_switch`).

Integration role:
- `main.c` selects one `iwl_dvm_cfg` by `device_family`, and the rest of the driver uses the resulting hook table for HW params, channel switching, temperature reporting, BT support, and power/thermal quirks.
- Sensitivity table pointers are stored into `priv->hw_params.sens` and consumed by calibration code elsewhere.

Risks:
- Channel switch timing logic is duplicated across 5000/6000 variants and depends on subtle TSF/beacon arithmetic.
- `iwl_beacon_time_mask_low/high` use `(1 << tsf_bits)` on `u32`; safe for the current constant `22`, but brittle if reused differently.
- Family behavior is scattered across many config bits; missing one in a new family mapping would silently degrade features.

Study notes:
- Treat `iwl_dvm_cfg` as the per-chip capability descriptor.
- Compare 5000 vs 6000 channel switch code to spot only allocation/command-struct differences, not algorithmic changes.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/eeprom.c`

Purpose: reads EEPROM/OTP NVM contents, verifies signatures, parses calibration/radio/SKU/channel data, and builds `iwl_nvm_data` plus cfg80211/mac80211 band/channel tables.

Important symbols/configuration:
- EEPROM/OTP addressing model: indirect address masks and link offsets (`INDIRECT_*`, `EEPROM_LINK_*`), `eeprom_indirect_address()`, `iwl_eeprom_query_addr()`, `iwl_eeprom_query16()`.
- Calibration records: `struct iwl_eeprom_calib_hdr`, `iwl_eeprom_read_calib()`.
- Regulatory/channel layout: static EEPROM band channel arrays 1..7, `struct iwl_eeprom_channel`, `enum iwl_eeprom_channel_flags`.
- Enhanced TX power parsing for newer devices: `struct iwl_eeprom_enhanced_txpwr`, `iwl_get_max_txpwr_half_dbm()`, `iwl_eeprom_enhanced_txpower()`.
- Channel map build: `iwl_init_band_reference()`, `iwl_init_channel_map()`, `iwl_mod_ht40_chan_info()`.
- Raw NVM access: semaphore helpers, signature verification, OTP init/list traversal (`iwl_eeprom_acquire_semaphore`, `iwl_eeprom_verify_signature`, `iwl_find_otp_image`, `iwl_read_eeprom`).
- Final parse entrypoint: `iwl_parse_eeprom_data()`.

Dependencies:
- Requires transport register access (`iwl_read32/write32/poll_bits`), RF config/eeprom params from `struct iwl_rf_cfg`, and helper initializers such as `iwl_init_sband_channels()` / `iwl_init_ht_hw_capab()` from external NVM utilities.
- Populates standard kernel/mac80211 types: `ieee80211_rate`, `ieee80211_channel`, `ieee80211_supported_band`.

Integration role:
- `main.c` calls `iwl_read_eeprom()` then `iwl_parse_eeprom_data()` during op-mode start.
- Output `priv->nvm_data` drives antenna masks, SKU capabilities, channel list, max TX power, temperature calibration, MAC addresses, and later family-specific config.

Risks:
- Heavy reliance on raw offsets and packed layouts; endian or bounds mistakes are easy.
- OTP traversal depends on firmware-era link-list conventions and `max_ll_items`; corruption yields partial or invalid NVM.
- `iwl_cfg80211_rates` uses `5.5 * 10`, which relies on C constant conversion to produce `55`; correct here but stylistically surprising.

Study notes:
- Follow the pipeline in order: low-level read -> signature/semaphore -> OTP/EEPROM blob -> parsed `iwl_nvm_data` -> channel/band tables.
- Distinguish “channel validity from regulatory EEPROM” from later “max TX power refinement from enhanced TXP records”.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/led.c`

Purpose: LED control integration for link/activity indication, including firmware LED commands and mac80211 throughput-triggered blinking.

Important symbols/configuration:
- `iwl_blink[]`: throughput-to-blink-period table used by mac80211 TPT trigger.
- `iwlagn_led_enable()`: enables LED register in hardware.
- `iwl_blink_compensation()`: adjusts blink timing using per-device `led_compensation`.
- `iwl_send_led_cmd()` and `iwl_led_cmd()`: build/send `REPLY_LEDS_CMD` and cache last on/off state in `priv->blink_on/off`.
- LED classdev callbacks: `iwl_led_brightness_set`, `iwl_led_blink_set`.
- Lifecycle: `iwl_leds_init()`, `iwl_leds_exit()`.

Dependencies:
- Linux LED subsystem (`led_classdev_register`), mac80211 LED trigger helpers, module params (`iwlwifi_mod_params.led_mode`), and firmware command transport via `iwl_dvm_send_cmd`.

Integration role:
- `mac80211.c` calls `iwl_leds_init()` during HW registration and `iwlagn_led_enable()` on device start.
- LED mode may be default/blink/rf-state based on module param or device config.

Risks:
- LED updates are dropped if firmware is not `STATUS_READY`; user-visible LED state can lag actual link state during transitions.
- Allocation of `priv->led.name` must be paired with unregister/free; current lifecycle does that, but failures after registration need exact handling.
- Compensation math shifts by 6 and assumes a nonzero compensation factor from HW config.

Study notes:
- Control path is split: Linux LED API callbacks enter driver, then driver translates into firmware LED command semantics.
- The throughput blink trigger is mostly mac80211-driven; the driver mainly supplies the table and firmware command bridge.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/led.h`

Purpose: minimal LED public header for DVM, exporting constants and init/exit/enable hooks with `CONFIG_IWLWIFI_LEDS` stubs.

Important symbols/configuration:
- `IWL_LED_SOLID`, `IWL_DEF_LED_INTRVL`, `IWL_LED_ACTIVITY`, `IWL_LED_LINK`.
- Real declarations when LEDs are enabled; no-op inline fallbacks otherwise.

Dependencies:
- Forward-declares `struct iwl_priv`; actual command struct definitions come from other headers.

Integration role:
- Lets the rest of DVM call LED hooks unconditionally without `#ifdef` noise.
- `dev.h` includes it so `struct iwl_priv` can embed `led_classdev` fields under `CONFIG_IWLWIFI_LEDS`.

Risks:
- Small header, but constants here must stay aligned with firmware command expectations used in `led.c`.

Study notes:
- This is mostly compile-time plumbing; behavior lives in `led.c`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/lib.c`

Purpose: mixed DVM library helpers covering TX power commands, basic temperature handling, IBSS station management, TX FIFO flush, Bluetooth coexistence runtime logic, RX chain selection, WoWLAN programming, and the generic DVM command send wrapper.

Important symbols/configuration:
- TX power: `iwlagn_send_tx_power()` clamps requested user limit against `nvm_data->max_tx_pwr_half_dbm`.
- Temperature: `iwlagn_temperature()` reads stats and hands off to thermal throttle.
- Queue flushing: `iwlagn_txfifo_flush()`, `iwlagn_dev_txfifo_flush()`.
- BT coexistence: lookup tables `iwlagn_def_3w_lookup` / `iwlagn_concurrent_lookup`, config sender `iwlagn_send_advance_bt_config()`, RSSI monitor logic, traffic-change work handler, UART/coex-profile parsing, reduced-TX-power and ACK/CTS kill-mask logic.
- RX chain logic: `iwl_get_active_rx_chain_count`, `iwl_get_idle_rx_chain_count`, `iwlagn_set_rxon_chain()`, `iwl_toggle_tx_ant()`.
- WoWLAN suspend path under `CONFIG_PM_SLEEP`: key material extraction, pattern programming, `iwlagn_suspend()`.
- Command funnel: `iwl_dvm_send_cmd()` / `iwl_dvm_send_cmd_pdu()` enforce RF-kill/CT-kill/FW-error/ucode-loaded checks and mutex rules.

Dependencies:
- Uses `dev.h` state heavily, many firmware structs/constants from `commands.h`/`agn.h`, transport send API, mac80211 station/RSSI/key helpers, and PM/WoWLAN interfaces.
- Several helper calls are external to this file (`iwl_send_prio_tbl`, `iwl_update_tkip_key`, `iwl_set_dynamic_key`, `iwl_tt_handler`, etc.).

Integration role:
- Acts as the operational glue between mac80211 callbacks and firmware.
- `iwl_dvm_send_cmd*()` is the common safe transport wrapper used across the DVM codebase.

Risks:
- BT coexistence code is highly stateful and workqueue-driven; races with scan, association mode, and multi-context behavior are explicitly worked around rather than structurally eliminated.
- WoWLAN key programming temporarily drops the mutex due to lock ordering; correctness relies on suspend-path assumptions.
- `iwlagn_set_rxon_chain()` directly mutates staging RXON based on multiple subsystems (BT, power save, calibration), making regressions easy.

Study notes:
- When debugging BT behavior, trace: notification handler -> workqueue -> chain/SMPS/RSSI adjustments -> `REPLY_BT_CONFIG`.
- The send wrapper is a good place to understand why commands may be rejected before transport submission.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/mac80211.c`

Purpose: mac80211-facing implementation for the DVM op-mode: hardware registration, start/stop, suspend/resume, interface management, station/key/AMPDU operations, scan/channel switch/filter/queue callbacks.

Important symbols/configuration:
- Interface capability tables: `iwlagn_sta_ap_limits`, `iwlagn_2sta_limits`, `iwlagn_iface_combinations_dualmode`.
- Registration setup: `iwlagn_mac_setup_register()` configures HW flags, features, WoWLAN support, queues, bands, LED setup, and registers `ieee80211_hw`.
- Bring-up/teardown: `__iwl_up()`, `iwlagn_mac_start()`, `iwlagn_mac_stop()`.
- PM/WoWLAN hooks under `CONFIG_PM_SLEEP`: `iwlagn_mac_suspend()`, `iwlagn_mac_resume()`, wakeup reporting.
- TX/key/AMPDU/station callbacks: `iwlagn_mac_tx`, `iwlagn_mac_set_key`, `iwlagn_mac_ampdu_action`, `iwlagn_mac_sta_state`, etc.
- Interface lifecycle: `iwlagn_mac_add_interface`, `iwlagn_mac_remove_interface`, `iwlagn_mac_change_interface`, helpers `iwl_set_mode`, `iwl_setup_interface`, `iwl_teardown_interface`.
- Scan/channel/filter/qos callbacks: `iwlagn_mac_hw_scan`, `iwlagn_mac_channel_switch`, `iwlagn_configure_filter`, `iwlagn_mac_conf_tx`.
- Exported ops table: `const struct ieee80211_ops iwlagn_hw_ops`.
- Allocation helper: `iwl_alloc_all()`.

Dependencies:
- Mac80211 core APIs dominate; also depends on nearly every DVM subsystem via `dev.h`, `agn.h`, scan/calib/power/key/rate-scaling helpers, and transport restart hooks.

Integration role:
- This is the external behavioral surface presented to the Linux wireless stack.
- Converts mac80211 events and state transitions into DVM internal state plus firmware commands.

Risks:
- Multi-context support is partial and repeatedly marked `MULTI-FIXME`; several paths assume BSS context ownership.
- Suspend/resume path documents firmware oddities (unclosed RBD after WoWLAN status), then forces restart-oriented recovery.
- Some failures are intentionally masked (e.g. rfkill during station changes, interface type change submission failure) to stay in sync with mac80211, which can hide device-side issues.

Study notes:
- Read together with `main.c`: `main.c` creates/registers the op-mode; this file defines the mac80211 contract after that.
- For association lifecycle debugging, follow interface add -> station add/state -> RXON/channel/HT config -> key programming.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/main.c`

Purpose: op-mode entrypoint and lifecycle manager for DVM: startup/shutdown, workqueue/timer setup, context initialization, ALIVE processing, beacon/BT/statistics/event-log handling, restart/error recovery, queue flow control, and module registration.

Important symbols/configuration:
- Host-command name table `iwl_dvm_cmd_names[]` and command-group registration `iwl_dvm_groups[]`.
- Core runtime helpers: `iwl_update_chain_flags()`, `iwlagn_send_beacon_cmd()`, `iwl_send_statistics_request()`, event tracing/dumping functions, `iwlagn_fw_error()`.
- Work/timer callbacks: beacon update, BT runtime/full concurrency, statistics periodic, ucode trace, tx flush, restart.
- Context setup: `iwl_init_context()` initializes BSS/PAN RXON contexts, command IDs, device types, queue/fifo maps, and mode constraints.
- Thermal config sender: `iwl_rf_kill_ct_config()`.
- ALIVE handling: `iwl_alive_start()` sets runtime-ready state, programs BT/calibration/Tx antennas/RXON/power mode.
- Teardown/restart helpers: `iwl_clear_driver_stations()`, `iwl_down()`, `iwlagn_prepare_restart()`.
- Op-mode start/stop: `iwl_op_mode_dvm_start()`, `iwl_op_mode_dvm_stop()`.
- Error/logging paths: `iwl_nic_error()`, `iwlagn_sw_reset()`, `iwl_dump_nic_error_log()`, `iwl_dump_nic_event_log()`.
- Transport queue hooks and RF-kill: `iwl_stop_sw_queue()`, `iwl_wake_sw_queue()`, `iwl_set_hw_rfkill_state()`.
- Module init/exit: registers rate control and op-mode.

Dependencies:
- Pulls together transport, NVM parsing, mac80211 registration, scan/power/thermal/BT modules, firmware metadata, and debugfs.
- Relies on externally defined helpers like `iwl_run_init_ucode`, `iwl_load_ucode_wait_alive`, `iwlagn_commit_rxon`, `iwl_setup_rx_handlers`, `iwl_tt_initialize`, etc.

Integration role:
- This is the top-level coordinator for the DVM op-mode. It selects `priv->lib` from `device_family`, reads/parses NVM, initializes internal state, registers with transport/mac80211, and handles recovery.
- Connects transport-layer callbacks (`iwl_op_mode_ops`) to DVM internals.

Risks:
- Startup ordering is delicate: transport start, EEPROM read, stop, parse, init, workqueue setup, context init, HW registration.
- Restart/error handling preserves some BT state across `iwl_down()` while clearing most other state; omissions here can create heisenbugs.
- Event-log parsing reads live firmware memory and works around firmware races; debugging output may itself reflect inconsistent snapshots.

Study notes:
- Best file for understanding full DVM lifecycle and subsystem boundaries.
- If tracing a crash/restart, focus on `iwl_nic_error()` -> `iwlagn_sw_reset()` -> `iwlagn_fw_error()` -> `restart` work -> `iwlagn_prepare_restart()`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/power.c`

Purpose: builds and applies firmware power-save commands for normal operation, thermal-throttle states, idle, WoWLAN, and forced CAM mode.

Important symbols/configuration:
- Module param `force_cam` disables power save entirely.
- Power policy tables: `range_0/1/2` and `apm_range_0/1/2`, each mapping abstract power levels to `iwl_powertable_cmd` plus DTIM skip counts.
- Builders: `iwl_static_sleep_cmd()`, `iwl_power_sleep_cam_cmd()`, `iwl_power_build_cmd()`.
- Sender/apply path: `iwl_set_power()`, `iwl_power_set_mode()`, `iwl_power_update_mode()`.
- Init: `iwl_power_initialize()` populates bus PM capability and resets cached command state.

Dependencies:
- Depends on mac80211 power-save flags/DTIM config via `priv->hw->conf`, transport PM support, BT coexistence settings, thermal-throttle state, scan state, and RX chain update logic from `iwl_update_chain_flags()`.

Integration role:
- Produces `POWER_TABLE_CMD` firmware commands and updates driver-side cached sleep commands.
- Called during ALIVE/setup, suspend/WoWLAN, configuration changes, and thermal/power state transitions.

Risks:
- Behavior is table-driven and non-obvious; effective sleep intervals are further adjusted by DTIM period, skip count, listen-interval caps, BT flags, and bus PM.
- Power changes are deferred during scans unless forced, so observed runtime state can temporarily differ from requested policy.
- RX chain updates are coupled to power changes but suppressed during chain-noise calibration.

Study notes:
- Separate “policy selection” (`iwl_power_build_cmd`) from “command normalization/capping” (`iwl_static_sleep_cmd`) and “firmware submission” (`iwl_power_set_mode`).
- Advanced PM (`priv->lib->adv_pm`) switches to the `apm_range_*` tables rather than changing algorithm shape elsewhere.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/power.h`

Purpose: power-management public header for DVM.

Important symbols/configuration:
- `struct iwl_power_mgr` caches current/next sleep commands, debug override level, and PCI bus PM capability.
- Public APIs: `iwl_power_set_mode()`, `iwl_power_update_mode()`, `iwl_power_initialize()`.

Dependencies:
- Includes `commands.h` for `struct iwl_powertable_cmd`; uses `struct iwl_priv` from including contexts.

Integration role:
- Exposes the minimal power-management state and APIs used by `dev.h`, `main.c`, suspend paths, and other runtime code.

Risks:
- Small interface, but correctness depends on callers respecting mutex/scan/rf-ready assumptions enforced in `power.c`.

Study notes:
- The header is intentionally thin; the substantive policy logic is all in `power.c`.
