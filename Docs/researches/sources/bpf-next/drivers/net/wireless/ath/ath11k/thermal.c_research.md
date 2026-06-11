# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/thermal.c

Source group: `group-002736-8d8a120c7456`
Grouped report: `Docs/researches/groups/group-002736-8d8a120c7456_research.md`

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
