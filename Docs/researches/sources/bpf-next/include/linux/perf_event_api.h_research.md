# Research: sources/bpf-next/include/linux/perf_event_api.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/perf_event_api.h`
- Thin wrapper that just includes `<linux/perf_event.h>`.
- Integration role is compatibility/convenience rather than adding new logic.
- Dependencies and risks are entirely inherited from `perf_event.h`.
- Study note: there is no separate API surface here; include analysis should point back to the main perf header.
