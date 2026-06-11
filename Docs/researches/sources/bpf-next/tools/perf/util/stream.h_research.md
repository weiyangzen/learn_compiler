# Research: sources/bpf-next/tools/perf/util/stream.h

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/stream.h`
- Purpose: public structures and APIs for hot-stream extraction/matching.
- Important symbols/config: `struct stream`, `struct evsel_streams`, `struct evlist_streams`, plus create/delete, lookup, match, and report entry points.
- Dependencies/integration: callers pass `evlist`/`evsel` and later inspect per-evsel hot streams or produce reports.
- Risks/study notes: ownership is simple but explicit: `evlist_streams__delete()` must clean both the evlist wrapper and per-evsel stream arrays.
