# Research: sources/bpf-next/drivers/nvme/host/hwmon.c

Source group: `group-002933-7944fe48cebd`
Grouped report: `Docs/researches/groups/group-002933-7944fe48cebd_research.md`

## `sources/bpf-next/drivers/nvme/host/hwmon.c`

Purpose: exposes NVMe controller temperature telemetry and thresholds through the Linux hwmon subsystem.

Important symbols/configuration:
- `struct nvme_hwmon_data` stores `ctrl`, cached SMART log buffer, and a `read_lock`.
- Threshold helpers: `nvme_get_temp_thresh` and `nvme_set_temp_thresh` wrap NVMe feature get/set for `NVME_FEAT_TEMP_THRESH`.
- Read/write/visibility hooks: `nvme_hwmon_read`, `nvme_hwmon_write`, `nvme_hwmon_is_visible`, `nvme_hwmon_read_string`.
- Sensor layout is fixed to composite + eight optional temperature sensors via `nvme_hwmon_info`.

Dependencies:
- NVMe admin helpers from `nvme.h`: `nvme_get_features`, `nvme_set_features`, `nvme_get_log`.
- hwmon core APIs and unit conversion helpers (`kelvin_to_millicelsius`, `millicelsius_to_kelvin`).
- Controller quirks: `NVME_QUIRK_NO_TEMP_THRESH_CHANGE`, `NVME_QUIRK_NO_SECONDARY_TEMP_THRESH`.

Integration role:
- `nvme_hwmon_init` allocates state, prefetches a SMART log, and registers a hwmon device bound to `ctrl->device`.
- `nvme_hwmon_exit` unregisters the hwmon device and frees cached buffers.
- Visibility gates expose only supported attributes based on controller thresholds and populated SMART sensor fields.

Risks:
- `is_visible` relies on `data->log->temp_sensor[]`, which is only refreshed at init and later reads; hot-changing sensor availability would not immediately change sysfs visibility.
- SMART log reads are serialized, but only around runtime reads; threshold reads/writes are separate admin commands and not coalesced.
- On SMART log fetch failure during init, hwmon support is skipped entirely.

Study notes:
- Composite temperature is channel 0; extra sensors are `temp_sensor[channel - 1]`.
- Alarm support is only exposed for the composite temperature (`critical_warning` temperature bit).
