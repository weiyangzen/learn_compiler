# Research: sources/bpf-next/include/linux/iio/accel/kxcjk_1013.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/iio/accel/kxcjk_1013.h`
- Purpose: platform data definition for the KXCJK-1013 accelerometer driver.
- Important symbols: `struct kxcjk_1013_platform_data` with interrupt polarity and `iio_mount_matrix`.
- Dependencies/integration: plugs board/platform configuration into the IIO accelerometer driver.
- Risks: only platform-data-era configuration is represented here; orientation is critical for correct axis interpretation.
- Study notes: this is a classic minimal driver-configuration header.
