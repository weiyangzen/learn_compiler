# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/thermal.h

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/thermal.h`
- Purpose: defines thermal state storage and compile-time API surface.
- Important symbols/config: `ATH12K_THERMAL_SYNC_TIMEOUT_HZ`, `struct ath12k_thermal` with `completion wmi_sync`, cached Celsius `temperature`, and `hwmon_dev`; feature gate is `IS_REACHABLE(CONFIG_THERMAL)`.
- Dependencies: relies on `ath12k_base` and `ath12k` from surrounding headers included earlier in the build.
- Integration role: embeds per-radio thermal synchronization state used by the hwmon read path and WMI event handler.
- Risks: note the split between `CONFIG_HWMON` in `thermal.c` and `CONFIG_THERMAL` in this header; registration and prototypes are controlled by slightly different config concepts.
- Study notes: the comment states `temperature` is protected by `data_lock`, matching the implementation.
