# Research: sources/bpf-next/drivers/firmware/arm_scmi/sensors.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/sensors.c`
- Purpose: large SCMI Sensor protocol implementation covering sensor/axis discovery, interval enumeration, config, readings, and two notification classes.
- Important symbols: many wire structs and bitfield macros; iterator-based discovery helpers (`iter_*` functions) for sensor descriptors, axis descriptors, axis extended names, and update intervals; public ops in `sensor_proto_ops`; notification support in `sensor_event_ops`/`sensor_protocol_events`.
- Dependencies/integration/risk/study notes: heavily depends on `ph->hops->iter_response_*`, `extended_name_get`, and version-dependent parsing between SCMIv2 and v3. Key risks are subtle buffer-layout walking with variable descriptor sizes, protocol-version assumptions called out in comments, a likely width mismatch in `scmi_sensor_config_get()` using `get_unaligned_le64()` into `u32 *sensor_config`, and non-fatal fallback behavior when optional interval/name retrieval fails.
