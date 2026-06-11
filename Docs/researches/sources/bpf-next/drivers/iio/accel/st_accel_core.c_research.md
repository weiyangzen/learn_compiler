# Research: sources/bpf-next/drivers/iio/accel/st_accel_core.c

Source group: `group-001924-83e469ee902f`
Grouped report: `Docs/researches/groups/group-001924-83e469ee902f_research.md`

## `sources/bpf-next/drivers/iio/accel/st_accel_core.c`
- Purpose: main shared implementation for a large family of ST-compatible accelerometers; defines channel formats, chip settings tables, sysfs attributes, ACPI orientation handling, and common probe flow.
- Important symbols: `st_accel_sensors_settings[]` is the core database, mapping WAI IDs and device names to channel width, ODR tables, full-scale tables, BDU, IRQ routing, SIM bit, boot time, and bus quirks. `st_accel_common_probe()` is the central bring-up path used by I2C/SPI frontends.
- Configuration/modeling: provides 8/12/16-bit channel templates with mount-matrix ext info; exposes `sampling_frequency_available` and `in_accel_scale_available`; raw/scale/frequency operations route through shared ST helper functions.
- Dependencies/integration: deeply coupled to `linux/iio/common/st_sensors.h`; optionally integrates ACPI `_ONT` orientation data via `apply_acpi_orientation()`, otherwise falls back to generic `iio_read_mount_matrix()`. Trigger allocation is conditional on `CONFIG_IIO_TRIGGER` and IRQ presence.
- Risks: this file is table-heavy and correctness depends on register constants being exact per variant; ACPI `_ONT` translation includes a vendor-specific remap matrix that is non-obvious; defaulting current fullscale/ODR to first table entries may matter for power/perf expectations.
- Study notes: the settings table is the real heart of the driver family. To understand a specific ST part, locate its entry here first, then follow `st_accel_common_probe()` into the common ST helper layer.
