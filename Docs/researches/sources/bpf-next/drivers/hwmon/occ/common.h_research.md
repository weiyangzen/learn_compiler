# Research: sources/bpf-next/drivers/hwmon/occ/common.h

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/occ/common.h`
- Purpose: shared OCC protocol and state definitions for transport and common layers.
- Important symbols: `struct occ_response`, poll-response headers, sensor block headers, `struct occ_sensor/occ_sensors`, dynamic `struct occ_attribute`, and the main `struct occ` state container with transport callback `send_cmd`.
- Configuration/dependencies: establishes the fixed response buffer size `OCC_RESP_DATA_BYTES` and the common lifecycle APIs `occ_setup()`, `occ_active()`, `occ_shutdown()`, `occ_update_response()`.
- Integration role: contract boundary between transport drivers (`p8_i2c.c`, `p9_sbe.c`) and the parser/sysfs code.
- Risks/study notes: packed structures and big-endian fields are central; `struct occ` also stores previous state snapshots for sysfs notifications, not just transport data.
