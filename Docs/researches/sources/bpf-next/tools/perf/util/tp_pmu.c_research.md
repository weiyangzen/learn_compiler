# Research: sources/bpf-next/tools/perf/util/tp_pmu.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/tp_pmu.c`
Enumerates tracepoint PMU events from tracingfs and exposes helpers to resolve IDs, check event presence, and feed generic PMU event callbacks. Important functions are `tp_pmu__id`, `tp_pmu__for_each_tp_event/sys`, `tp_pmu__for_each_event`, `tp_pmu__num_events`, and `tp_pmu__have_event`. Dependencies are tracing-path helpers, directory IO wrappers, PMU metadata callbacks, and perf PMU typing; integration role is discovery/metadata plumbing for tracepoint event selection. Risks come from filesystem races and string-based `sys:event` parsing.
