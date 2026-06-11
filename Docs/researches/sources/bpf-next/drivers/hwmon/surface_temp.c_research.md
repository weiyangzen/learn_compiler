# Research: sources/bpf-next/drivers/hwmon/surface_temp.c

Source group: `group-001897-6ee6ed50d37f`
Grouped report: `Docs/researches/groups/group-001897-6ee6ed50d37f_research.md`

## `sources/bpf-next/drivers/hwmon/surface_temp.c`
- Purpose: Surface Aggregator thermal subsystem driver exporting up to 16 SSAM temperature channels with labels.
- Important symbols: `ssam_tmp_get_available_sensors()` fetches the presence bitmask; `ssam_tmp_get_temperature()` converts 0.1 K units to milli-Celsius; `ssam_tmp_get_name()` validates null termination when copying the fixed-size name field.
- Dependencies/integration: Probe enumerates available sensors, fetches names per channel, stores them in `struct ssam_temp`, and registers a statically declared 16-channel hwmon temp table filtered at runtime by `is_visible`.
- Risks/study notes: The 16-channel limit and 18-byte name buffer are protocol observations encoded into the driver; probe fails if any name query fails; temperature reads are uncached synchronous SSAM operations.
