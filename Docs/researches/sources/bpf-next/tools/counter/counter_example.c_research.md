# Research: sources/bpf-next/tools/counter/counter_example.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/counter/counter_example.c`
- Purpose: minimal example using `/dev/counter0` watches plus event reads.
- Important symbols: static `watches[2]`, `COUNTER_ADD_WATCH_IOCTL`, `COUNTER_ENABLE_EVENTS_IOCTL`, `struct counter_event event_data[2]`.
- Dependencies/integration: depends only on the counter character device UAPI. It configures two count watches on channel 0 and reads paired events indefinitely.
- Risks/study notes: intentionally simple; error handling exits immediately and does not clean up partial watch state. Useful as the smallest possible reference for the watch/read ioctl flow.
