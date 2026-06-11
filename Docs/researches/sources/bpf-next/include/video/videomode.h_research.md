# Research: sources/bpf-next/include/video/videomode.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/video/videomode.h`
Small subsystem-neutral timing description header exposing `struct videomode` plus conversion helpers from `display_timing`/`display_timings`. Dependencies are `display_timing.h` and core types; integration is as a common timing representation between device tree/display subsystems, with little risk beyond unit correctness (`pixelclock` in Hz, porch/sync field meanings).
