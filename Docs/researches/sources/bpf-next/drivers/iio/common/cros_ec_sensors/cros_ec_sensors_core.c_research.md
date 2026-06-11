# Research: sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_sensors_core.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/cros_ec_sensors/cros_ec_sensors_core.c`
Shared infrastructure for ChromeOS EC sensor IIO drivers: host-command transport, buffer setup, sample-frequency/sysfs plumbing, FIFO integration, LPC shared-memory safe reads, calibration helpers, PM resume range restore, and sensorhub callback registration. Important symbols include `cros_ec_sensors_core_init()`, `cros_ec_sensors_core_register()`, `cros_ec_motion_send_host_cmd()`, `cros_ec_sensors_read_lpc()`, `cros_ec_sensors_read_cmd()`, `cros_ec_sensors_capture()`, and exported ext-info tables. Dependencies are broad: EC command protocol, sensorhub APIs, IIO kfifo/trigger paths, tracepoints, and device feature probing. Study notes: this file is the behavioral center of the ChromeOS stack; the LPC path uses busy/sample-id stability checks to avoid torn reads, while FIFO-capable devices bypass software triggers entirely.
