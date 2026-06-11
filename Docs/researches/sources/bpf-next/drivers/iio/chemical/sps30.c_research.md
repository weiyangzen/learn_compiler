# Research: sources/bpf-next/drivers/iio/chemical/sps30.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/chemical/sps30.c`
Transport-agnostic core for Sensirion SPS30 particulate matter sensors, built around `struct sps30_ops` and exposing PM1/PM2.5/PM4/PM10 as processed values plus fan cleaning controls and cleaning-period sysfs. Important functions are `sps30_float_to_int_clamped()`, `sps30_do_meas()`, `sps30_do_reset()`, `sps30_trigger_handler()`, `sps30_read_raw()`, and `sps30_probe()`. It depends on `sps30.h`, IIO triggered-buffer support, and transport implementations providing measurement/reset/info callbacks. Risks/study notes: the core keeps a simple internal reset/measuring state machine; values clamp at `SPS30_MAX_PM`; cleaning period writes force a reset to refresh readable state.
