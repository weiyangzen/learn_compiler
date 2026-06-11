# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tp_attach_query.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tp_attach_query.c`
- Purpose: validates tracepoint BPF attachment query semantics through perf events, including positive enumeration and negative ioctl cases.
- Important symbols: `serial_test_tp_attach_query()`, `perf_event_query_bpf`, `saved_prog_ids[]`, and the sequence of `PERF_EVENT_IOC_SET_BPF` / `PERF_EVENT_IOC_QUERY_BPF` ioctls.
- Dependencies: raw tracepoint ID file under tracing/debugfs, `bpf_prog_test_load()`, perf event syscalls/ioctls.
- Integration role: covers kernel bookkeeping for multiple programs attached to the same tracepoint perf event.
- Risks: relies on tracing filesystem layout and direct perf ioctls; error cleanup uses fallthrough labels and is easy to misread.
- Study notes: the test intentionally mixes “count only”, “full ID list”, invalid pointer, and undersized buffer queries.
