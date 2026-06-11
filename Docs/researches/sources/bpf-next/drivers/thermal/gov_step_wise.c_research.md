# Research: sources/bpf-next/drivers/thermal/gov_step_wise.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/gov_step_wise.c`
- Purpose: classic thermal governor that increments or decrements cooling one step at a time based on trip status and temperature trend.
- Key symbols: `get_target_state()` handles initialized vs uninitialized instances and applies lower/upper clamps; `thermal_zone_trip_update()` recomputes per-instance targets and marks cdevs dirty; `step_wise_manage()` updates all non-critical/non-hot trips then flushes cdev updates.
- Dependencies/integration: depends on thermal trend computation (`get_tz_trend()`), trip thresholds, and thermal instance bounds.
- Risks/study notes: target decisions are relative to current cdev state, so shared cdev interactions matter; uninitialized instances start from current cdev state rather than instance target history.
