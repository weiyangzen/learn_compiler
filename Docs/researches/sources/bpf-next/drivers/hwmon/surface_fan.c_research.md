# Research: sources/bpf-next/drivers/hwmon/surface_fan.c

Source group: `group-001897-6ee6ed50d37f`
Grouped report: `Docs/researches/groups/group-001897-6ee6ed50d37f_research.md`

## `sources/bpf-next/drivers/hwmon/surface_fan.c`
- Purpose: Surface System Aggregator Module fan hwmon bridge exposing SSAM-reported RPM as a standard fan input.
- Important symbols: `SSAM_DEFINE_SYNC_REQUEST_CL_R(__ssam_fan_rpm_get, ...)` defines the transport request; `surface_fan_hwmon_read()` issues that request and converts little-endian RPM data.
- Dependencies/integration: Binds to an SSAM device ID, registers a single read-only hwmon fan channel, and depends entirely on the Surface Aggregator device framework.
- Risks/study notes: The read callback does not branch on `type/attr`, so correctness relies on hwmon only invoking supported combinations; there is no caching, so every read issues a synchronous SSAM request.
