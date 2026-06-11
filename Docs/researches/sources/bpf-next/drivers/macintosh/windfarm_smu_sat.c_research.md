# Research: sources/bpf-next/drivers/macintosh/windfarm_smu_sat.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_smu_sat.c`
- Purpose: exposes SMU “satellite” controller sensors and exports `smu_sat_get_sdb_partition()` for other thermal drivers.
- Key symbols: `struct wf_sat`, `struct wf_sat_sensor`, `wf_sat_read_cache()`, `wf_sat_sensor_get()`, `smu_sat_get_sdb_partition()`. Sensor cache age is capped at `800 ms`.
- Dependencies/integration: I2C SMBus access, OF child node inspection, Windfarm registration, and global `sats[2]` lookup by chip index. `pm112` pulls SAT SDB partitions through the exported helper.
- Risks/study notes: `smu_sat_get_sdb_partition()` allocates and returns a buffer the caller must free. Sensor naming encodes core numbers (`cpu-temp-%d`, `cpu-power-%d`). Global `sats[]` makes presence/removal of SAT devices observable process-wide.
