# Research: sources/bpf-next/drivers/thermal/gov_bang_bang.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/gov_bang_bang.c`
- Purpose: hysteresis-based on/off governor for binary cooling devices such as fans.
- Key symbols: `bang_bang_set_instance_target()` only expects targets `0/1/THERMAL_NO_TARGET`; `bang_bang_trip_crossed()` toggles instances on crossing; `bang_bang_manage()` initializes targets from current temperature vs trip threshold.
- Dependencies/integration: plugs into `struct thermal_governor` via `.trip_crossed`, `.manage`, `.update_tz`; relies on per-trip `thermal_instances` lists and thermal core threshold bookkeeping.
- Risks/study notes: assumes binary semantics, so non-binary cooling devices are a poor fit; `tz->governor_data` is reused as a one-bit initialization marker.
