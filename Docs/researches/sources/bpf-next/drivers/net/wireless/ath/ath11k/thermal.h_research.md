# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/thermal.h

Source group: `group-002736-8d8a120c7456`
Grouped report: `Docs/researches/groups/group-002736-8d8a120c7456_research.md`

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
