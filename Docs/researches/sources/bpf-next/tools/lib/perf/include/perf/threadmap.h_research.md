# Research: sources/bpf-next/tools/lib/perf/include/perf/threadmap.h

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/include/perf/threadmap.h`
Public API for thread maps: constructors, PID getters/setters, lookup by PID, comm access, size query, and refcounted get/put. It is a lightweight companion to CPU maps used by `evsel`/`evlist`; callers must respect opaque ownership and not assume storage details from the header alone.
