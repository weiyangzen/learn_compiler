# Research: sources/bpf-next/tools/lib/perf/threadmap.c

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/threadmap.c`
Implements the refcounted thread-map container with realloc-backed flexible storage, PID assignment, optional `comm` ownership, lookup by PID, and delete-on-last-put semantics. Important details are `perf_thread_map__realloc`, `perf_thread_map__new_array/new_dummy`, and freeing each `comm` on delete; risks are manual memory ownership, asserts/WARNs on refcount misuse, and the implicit `NULL map => dummy single thread` convention in `nr/pid/idx`.
