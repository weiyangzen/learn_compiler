# Research: sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_lid_angle.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_lid_angle.c`
Simple IIO driver for ChromeOS EC lid-angle reporting. Important symbols are `cros_ec_sensors_read_lid_angle()`, `cros_ec_lid_angle_read()`, a fixed two-channel layout (angle + timestamp), and probe setup using `cros_ec_sensors_core_init()` plus triggered buffer capture. Dependencies are the core helper library and `MOTIONSENSE_CMD_LID_ANGLE`; it is a virtual sensor distinct from the axis-based drivers. Study note: buffer capture is inherited from core, but direct reads just query the EC synchronously under `cmd_lock`.
