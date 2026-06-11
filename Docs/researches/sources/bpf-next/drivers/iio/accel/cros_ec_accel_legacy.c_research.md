# Research: sources/bpf-next/drivers/iio/accel/cros_ec_accel_legacy.c

Source group: `group-001922-57509eda8274`
Grouped report: `Docs/researches/groups/group-001922-57509eda8274_research.md`

## `sources/bpf-next/drivers/iio/accel/cros_ec_accel_legacy.c`
Legacy ChromeOS EC accelerometer IIO driver built on the Chrome EC sensor core helpers. It mainly adapts older EC motion-sense access patterns: `cros_ec_accel_legacy_read_cmd()` dumps multiple sensors via host command, read/write callbacks expose fixed scale and fixed 10 Hz sample rate, and channel definitions apply axis rotation to match HTML5 orientation expectations. Dependencies are `cros_ec_sensors_core_*`, EC command/protocol headers, IIO triggered-buffer infrastructure, and platform-device registration. Integration role: `cros_ec_sensors_core_init/register()` do most platform integration while this file supplies legacy read semantics, channel metadata, and lid/display sign inversion. Risks/study notes: calibration writes are intentionally ignored rather than rejected, scale/frequency are hard-coded, and behavior differs depending on whether EC memory-mapped reads are available.
