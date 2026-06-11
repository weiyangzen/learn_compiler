# Research: sources/bpf-next/drivers/s390/block/dasd_proc.c

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_proc.c`
- Purpose: exposes `/proc/dasd/devices` and `/proc/dasd/statistics`.
- Important symbols/config: seq-file iterator `dasd_devices_*`; profile toggles `dasd_stats_all_block_on/off/reset`; proc write parser accepts `set on`, `set off`, and `reset`.
- Dependencies/integration: reads live `dasd_device`/`dasd_block` state via `dasd_device_from_devindex`; uses global/profile data guarded by spinlocks; gated profiling behavior under `CONFIG_DASD_PROFILE`.
- Risks/study notes: device/statistics walks are O(`dasd_max_devindex`); proc write parsing is intentionally small/simple and rejects anything else; statistics text is compiled out cleanly when profiling is disabled.
