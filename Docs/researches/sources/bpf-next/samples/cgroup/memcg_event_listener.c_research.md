# Research: sources/bpf-next/samples/cgroup/memcg_event_listener.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/cgroup/memcg_event_listener.c`
- Purpose: cgroup v2 memory-event monitor using `inotify` on `memory.events`.
- Key pieces: `struct memcg_events` stores current counters plus watch metadata; `read_memcg_events()` parses lines for `low`, `high`, `max`, `oom`, `oom_kill`, and `oom_group_kill`, tracks increases, and optionally prints diffs; `monitor_events()` polls the inotify fd and dispatches to `process_memcg_events()`.
- Integration/risk/study notes: contrasts with the v1 listener by using file-change notification rather than `eventfd`; parsing assumes a fixed counter set and order, so added or reordered counters can produce warnings/errors; cleanup is unreachable in the current infinite-monitor loop.
