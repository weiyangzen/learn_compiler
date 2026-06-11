# Research: sources/bpf-next/include/video/of_display_timing.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/of_display_timing.h`
Purpose: device-tree helpers for parsing display timing descriptions. Important symbols are `OF_USE_NATIVE_MODE`, `of_get_display_timing()`, `of_get_display_timings()`, and the CONFIG_OF-disabled inline stubs that return `-ENOSYS` or `NULL`. Dependencies are `linux/errno.h` and forward declarations of DT and timing structs; integration is a build-time abstraction over OF parsing; risks are callers confusing “feature unavailable” with “parse failed” and forgetting to handle the stub paths. Study note: this header is mostly about conditional compilation behavior.
