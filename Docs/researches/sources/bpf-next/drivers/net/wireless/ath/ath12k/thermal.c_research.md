# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/thermal.c

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/thermal.c`
- Purpose: exposes device temperature through hwmon/sysfs and synchronizes a WMI temperature request/response with firmware.
- Important symbols/config: `ath12k_thermal_temp_show()` sends `ath12k_wmi_send_pdev_temperature_cmd()`, waits on `ar->thermal.wmi_sync` up to `ATH12K_THERMAL_SYNC_TIMEOUT_HZ`, and returns millidegrees Celsius via `temp1_input`. `ath12k_thermal_event_temperature()` stores the reading and completes the waiter.
- Dependencies: hwmon registration APIs, sysfs sensor attributes, `guard(wiphy)` serialization, `ar->data_lock`, and firmware temperature event delivery through WMI.
- Integration role: per-radio registration in `ath12k_thermal_register()` attaches `ath12k_hwmon` to each active `wiphy->dev`; unregister tears them down symmetrically.
- Risks: the read path is synchronous and depends on a firmware round-trip; if firmware is slow or stopped, userspace sysfs reads block until timeout. It also requires `ATH12K_HW_STATE_ON`, so it does not support off/on-transition diagnostics.
- Study notes: cleanup logic in `ath12k_thermal_register()` rolls back previously registered radios on partial failure, which matters for multi-radio bring-up.
