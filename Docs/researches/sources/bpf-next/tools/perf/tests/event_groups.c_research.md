# Research: sources/bpf-next/tools/perf/tests/event_groups.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/event_groups.c`
- Purpose: probes whether mixing hardware, software, and uncore PMU events into one group succeeds or fails as expected.
- Important symbols/config: `types[]`/`configs[]` enumerate one hw, one sw, and one detected uncore event; `setup_uncore_event()` picks a known uncore PMU; `run_test()` predicts failure when hw and uncore appear together.
- Dependencies/integration: uses `perf_pmus__scan()`, raw `sys_perf_event_open()`, and perf’s PMU discovery.
- Risks/study notes: strongly environment-dependent because uncore PMU names/configs are architecture-specific and may require permissions; expected-failure logic is intentionally narrow and encoded via bit tests.
