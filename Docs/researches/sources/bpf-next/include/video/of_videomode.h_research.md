# Research: sources/bpf-next/include/video/of_videomode.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/of_videomode.h`
Purpose: thin DT helper declaration for converting a selected timing entry into a `videomode`. The only API is `of_get_videomode(struct device_node *np, struct videomode *vm, int index)`, with forward declarations only. Integration role is narrower than `of_display_timing.h` and likely sits one layer higher in display code; risk is sparse documentation, so index semantics and error handling are opaque from the header alone. Study note: read alongside the implementation or callers, not in isolation.
