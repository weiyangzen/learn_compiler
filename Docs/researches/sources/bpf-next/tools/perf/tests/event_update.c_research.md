# Research: sources/bpf-next/tools/perf/tests/event_update.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/event_update.c`
- Purpose: validates synthesis of `PERF_RECORD_EVENT_UPDATE` records for unit, scale, name, and CPU-map changes.
- Important symbols/config: `process_event_*` validators inspect the serialized update record bodies; `test__event_update()` allocates an event id, mutates `evsel` fields, and synthesizes each update.
- Dependencies/integration: uses default `evlist` creation, synthetic-event helpers, and CPU-map deserialization.
- Risks/study notes: the scale check uses exact floating-point equality on `0.123`, which is acceptable here only because both producer and consumer are in-process and share the same representation.
