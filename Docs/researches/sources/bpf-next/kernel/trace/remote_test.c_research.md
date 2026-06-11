# Research: sources/bpf-next/kernel/trace/remote_test.c

Source group: `group-003944-749dc40fd0b8`
Grouped report: `Docs/researches/groups/group-003944-749dc40fd0b8_research.md`

## `sources/bpf-next/kernel/trace/remote_test.c`
- Purpose: test module for the trace-remote interface; registers a remote tracing backend named `"test"` and backs it with per-CPU `simple_ring_buffer` instances.
- Important symbols: per-CPU `simple_rbs`, global `remote_test_buffer_desc`, mutex `simple_rbs_lock`, and callback table `trace_remote_callbacks`.
- Load/unload path: `remote_test_load()` allocates a `trace_buffer_desc`, asks `trace_remote_alloc_buffer()` to describe per-CPU pages, then builds a `simple_ring_buffer` per CPU via `remote_test_load_simple_rb()`. `remote_test_unload()` tears those down and frees the trace buffer description.
- Runtime operations: `remote_test_enable_tracing()`, `remote_test_swap_reader_page()`, `remote_test_reset()`, and `remote_test_enable_event()` adapt trace-remote control operations to the simple ring buffer backend. `remote_test_init_tracefs()` creates a tracefs write-only file `write_event`.
- Event injection: `write_event_write()` parses an integer from userspace, checks `remote_event_selftest.enabled`, disables preemption to target the current CPU buffer, reserves a `remote_event_format_selftest`, fills `hdr.id` and payload `id`, then commits.
- Dependencies: `linux/simple_ring_buffer.h`, `linux/trace_remote.h`, tracefs, per-CPU APIs, generated remote-event definitions from `remote_test_events.h`.
- Risks/study notes: comments explicitly note load/unload vs `write_event` races; `remote_test_enable_event()` relies on the generated event’s `enabled` field and calls that “a bit racy”; unload error handling looks suspicious because `err_unload` iterates `remote_test_buffer_desc` before that global is assigned.
