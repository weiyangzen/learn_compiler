# Research: sources/bpf-next/include/linux/platform_data/cros_ec_sensorhub.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/cros_ec_sensorhub.h`
- Sensor-hub support header for ChromeOS EC MEMS/IIO integration. It models sensor IDs, FIFO/ring samples, timestamp filtering, and callback registration.
- Important symbols: `struct cros_ec_sensor_platform`, push callback typedef `cros_ec_sensorhub_push_data_cb_t`, `struct cros_ec_sensors_ring_sample`, overflow/filter/batch-state structs, and the top-level `struct cros_ec_sensorhub`.
- Dependencies: `ktime`, `mutex`, `notifier`, and `cros_ec_commands.h`; it also forward-declares `struct iio_dev`. The hub stores parsed `ec_params_motion_sense` / `ec_response_motion_sense` buffers from the EC ABI.
- Integration role: sits between EC motion-sense FIFO events and per-sensor IIO devices, handling timestamp correction/interpolation and fanout via registered push callbacks.
- Risks/study notes: timestamp quality is a major concern here, reflected by overflow tracking, median-filter history, and “future timestamp” shaving counters. The packed ring sample layout and per-sensor batching logic are likely correctness hotspots.
