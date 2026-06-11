# Research: sources/bpf-next/drivers/hwmon/intel-m10-bmc-hwmon.c

Source group: `group-001885-2bec64a69f0d`
Grouped report: `Docs/researches/groups/group-001885-2bec64a69f0d_research.md`

## `sources/bpf-next/drivers/hwmon/intel-m10-bmc-hwmon.c`
- Purpose: generic hwmon frontend for Intel MAX10 BMC telemetry, with board-specific sensor tables for N3000, D5005, N5010, and N6000 accelerators.
- Important symbols/config: each `m10bmc_sdata` row maps BMC register offsets for input/max/crit/hyst/min plus a multiplier and label; `m10bmc_hwmon_board_data` ties those tables to large `HWMON_CHANNEL_INFO` layouts; `do_sensor_read()` treats `0xdeadbeef` as invalid sensor data.
- Dependencies/integration: platform driver layered on top of the `intel_m10bmc` MFD core, using `m10bmc_sys_read()` to fetch telemetry and `devm_hwmon_device_register_with_info()` to surface it.
- Risks/study notes: almost all behavior is declarative in the tables, so correctness depends on offset/multiplier accuracy; ops are read-only even where max/crit/min registers exist; zero register offsets are used as “attribute unsupported” sentinels, so the hwmon layout and tables must stay perfectly aligned.
