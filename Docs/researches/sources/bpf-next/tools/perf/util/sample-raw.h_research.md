# Research: sources/bpf-next/tools/perf/util/sample-raw.h

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/sample-raw.h`
- Purpose: declarations for raw sample interpretation hooks.
- Important symbols: `evlist__s390_sample_raw()`, `evlist__amd_sample_raw()`, `evlist__has_amd_ibs()`, `evlist__init_trace_event_sample_raw()`.
- Dependencies/config: forward declarations only.
- Integration role: common header linking generic dispatcher and architecture backends.
- Risks: include guard comment mismatches actual macro name at end.
- Study notes: AMD raw support is declared but not shown in this subset.
