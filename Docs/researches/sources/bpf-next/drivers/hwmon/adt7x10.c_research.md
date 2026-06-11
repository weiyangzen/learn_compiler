# Research: sources/bpf-next/drivers/hwmon/adt7x10.c

Source group: `group-001879-9d3833d69914`
Grouped report: `Docs/researches/groups/group-001879-9d3833d69914_research.md`

## `sources/bpf-next/drivers/hwmon/adt7x10.c`
- Purpose: common hwmon core for ADT7410/7420/7422 and ADT7310/7320 temperature sensors, shared by both I2C and SPI transport shims.
- Important symbols: `struct adt7x10_data` stores current vs original config and a “temperature valid” flag; `ADT7X10_TEMP_TO_REG()` / `ADT7X10_REG_TO_TEMP()` implement 13-bit vs 16-bit decoding; `adt7x10_hyst_read/write()` handle the chip’s single 4-bit hysteresis register as absolute sysfs values; `adt7x10_irq_handler()` converts hardware alarm state into `hwmon_notify_event()` calls.
- Dependencies/integration: transport-independent `regmap`, modern hwmon callbacks/channel info, devm cleanup via `adt7x10_restore_config()`, and PM hooks that power down the chip on suspend and restore mode on resume.
- Risks: probe forcibly changes device mode to continuous 16-bit comparator/event operation, overriding firmware defaults; only `hwmon_temp_max_hyst` is writable even though min/crit hysteresis are readable views onto the same shared register; the initial temperature read blocks on `adt7x10_temp_ready()` with up to ~360 ms of sleeps.
- Study notes: this file defines the effective hwmon ABI for both `adt7310.c` and `adt7410.c`; the front-end files only provide register transport.
