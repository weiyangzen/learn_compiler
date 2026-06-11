# Research: sources/bpf-next/drivers/hwmon/peci/common.h

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/peci/common.h`
Purpose: shared cache/update helpers for PECI hwmon sensors.

- Important symbols: `PECI_HWMON_UPDATE_INTERVAL` is `HZ`; `struct peci_sensor_state` stores `valid` and `last_updated`; `struct peci_sensor_data` bundles a `s32 value` with its state; `peci_sensor_need_update()` and `peci_sensor_mark_updated()` implement the cache policy.
- Dependencies: uses `jiffies`, `time_after()`, kernel scalar types.
- Integration role: both `cputemp.c` and `dimmtemp.c` use this to avoid duplicate cache-timing logic.
- Risks: header assumes inclusion in a context where `HZ`, `jiffies`, and `time_after` are already visible.
- Study notes: minimal but central; all sensor freshness semantics in the PECI subtree flow through these helpers.
