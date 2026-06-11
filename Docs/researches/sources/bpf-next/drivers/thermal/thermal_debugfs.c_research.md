# Research: sources/bpf-next/drivers/thermal/thermal_debugfs.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_debugfs.c`
- Purpose: debugfs-based statistics and history for cooling devices and thermal zones.
- Important symbols: `struct thermal_debugfs`, `cdev_debugfs`, `tz_debugfs`, `thermal_debug_cdev_state_update()`, `thermal_debug_cdev_add/remove()`, `thermal_debug_tz_trip_up/down()`, `thermal_debug_update_trip_stats()`, `thermal_debug_tz_resume()`.
- Dependencies: debugfs, seq_file helpers, ktime, thermal core internals.
- Integration role: cooling devices get per-state residency and transition tables under `debugfs/thermal/cooling_devices/<id>/`; zones get mitigation episode histories under `debugfs/thermal/thermal_zones/<id>/mitigations`. Core calls into this file on trip crossings, cdev state changes, add/remove, and resume.
- Risks: stats are best-effort and lock-protected separately from thermal core locks, so readers should treat them as observational tooling, not authoritative control-plane state. Episodes assume trip IDs are manageable within current zone topology.
- Study notes: the mitigation episode model is sophisticated: one episode spans nested trip crossings, recording per-trip duration/min/avg plus episode max temperature.
