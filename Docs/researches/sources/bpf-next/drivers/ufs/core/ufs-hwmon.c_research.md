# Research: sources/bpf-next/drivers/ufs/core/ufs-hwmon.c

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs-hwmon.c`
- Purpose: exposes UFS temperature-related exception events and attributes through the hwmon subsystem.
- Important symbols: `ufs_hwmon_probe()/remove()/notify_event()`; `ufs_hwmon_read()` reads enable/crit/lcrit/input; `ufs_hwmon_write()` toggles urgent-temp exception bits; `ufs_get_temp()` converts UFS attribute encoding to milli-Celsius via `(value - 80) * 1000`.
- Dependencies: hwmon core, UFS query-attribute interface, `host_sem`, runtime PM, and exception-event mask helpers.
- Integration role: converts UFS-native attributes and EE notifications into standard hwmon files and alarm notifications.
- Risks: access is refused while shutdown/user access is blocked; write path only supports enable 0/1; temperature `0` is treated as no data; code currently ignores `type`/`channel` beyond expected single-temp shape.
