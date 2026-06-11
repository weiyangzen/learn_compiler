# Research: sources/bpf-next/tools/perf/util/top.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/top.h`
Defines the `perf_top` state object, including the embedded `perf_tool`, recording options, sample counters, UI mode flags, filtering state, queueing for ordered events, and terminal size. Integration role is the shared state bundle for perf-top implementations. Study note: this header shows how many subsystems top spans: recording, histograms, event ordering, annotation, and optional TUI.
