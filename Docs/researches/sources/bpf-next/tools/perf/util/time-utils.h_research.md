# Research: sources/bpf-next/tools/perf/util/time-utils.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/time-utils.h`
Public interface for time-interval parsing and formatting plus inline `rdclock()` on `CLOCK_MONOTONIC`. Integration role is shared utility for CLI parsing and reporting. Study note: the relative-time API requires session metadata to be populated, and the header makes that dependency visible via forward-declared `perf_session`.
