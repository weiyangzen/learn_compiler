# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_wakeup_source.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_wakeup_source.c`
- Purpose/integration: syscall-triggered iterator over kernel wakeup sources using new ksym helpers and a ring buffer for per-source snapshots.
- Key symbols/deps/risks: ringbuf `rb`, ksyms `bpf_wakeup_sources_*`, `bpf_wakeup_sources_get_head()`, and `iterate_wakeupsources()`. It acquires a read lock, walks the list up to `MAX_LOOP_ITER`, derives `struct wakeup_source *` from the embedded list node with CO-RE offsets, computes active-time deltas, and submits `wakeup_event_t` records. The loop is carefully bounded; list layout and ksym availability are critical dependencies.
