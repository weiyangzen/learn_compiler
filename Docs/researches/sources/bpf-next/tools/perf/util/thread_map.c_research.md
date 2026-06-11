# Research: sources/bpf-next/tools/perf/util/thread_map.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/thread_map.c`
Builds `perf_thread_map` instances from `/proc`, from explicit pid/tid strings, or from serialized perf events, and can populate cached comm strings. Important pieces are `thread_map__new_*`, `thread_map__read_comms`, `thread_map__new_event`, `thread_map__has`, and `thread_map__remove`. Dependencies are procfs, `strlist`, internal threadmap allocation helpers, and perf event thread-map record layout; it is the user-facing thread-selection materializer for perf stat/record style code. Risks are mostly around procfs races and partial allocation growth when enumerating all tasks.
