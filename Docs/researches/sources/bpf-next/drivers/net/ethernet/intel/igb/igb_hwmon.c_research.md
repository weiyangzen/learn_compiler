# Research: sources/bpf-next/drivers/net/ethernet/intel/igb/igb_hwmon.c

Source group: `group-002514-2e94854208a2`
Grouped report: `Docs/researches/groups/group-002514-2e94854208a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igb/igb_hwmon.c`
- Purpose: optional `hwmon` integration for thermal sensor exposure on supported adapters.
- Important symbols:
  - Sysfs show handlers: `igb_hwmon_show_location`, `igb_hwmon_show_temp`, `igb_hwmon_show_cautionthresh`, `igb_hwmon_show_maxopthresh`.
  - Attribute builder: `igb_add_hwmon_attr`.
  - Entry points: `igb_sysfs_init`, `igb_sysfs_exit`.
  - Static I2C device descriptor: `i350_sensor_info`.
- Dependencies:
  - Built only under `CONFIG_IGB_HWMON`.
  - Uses `adapter->hw.mac.ops.init_thermal_sensor_thresh` and `get_thermal_sensor_data`.
  - Relies on `struct hwmon_buff` / `struct hwmon_attr` from `igb.h`, plus Linux hwmon/i2c/sysfs APIs.
- Integration role:
  - Creates per-sensor sysfs attributes and registers a hwmon device associated with an I2C client.
  - Consumes thermal sensor data already maintained by MAC-specific callbacks.
- Risks:
  - `igb_sysfs_del_adapter` is empty, so cleanup relies entirely on devm-managed resources and implicit device teardown.
  - Attribute creation assumes sensor slots with `location != 0` are fully initialized.
  - Uses `sprintf` into sysfs buffers; standard in kernel style here, but format paths are simple and fixed.
- Study notes:
  - Temperature-related values are converted to millidegrees before export.
  - The code registers four attributes per active sensor: label, input, max, crit.
  - If MAC thermal ops are absent or initialization fails, hwmon support silently stays disabled rather than partially registering.
