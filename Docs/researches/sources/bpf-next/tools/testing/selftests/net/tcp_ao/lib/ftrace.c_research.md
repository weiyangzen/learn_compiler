# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/ftrace.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/ftrace.c`
- Purpose: generic tracefs instance manager for selftests, including mount/unmount, per-instance configuration, background `trace_pipe` reader thread, buffering, and cleanup.
- Important symbols/config: temporary mount path `ksft-ftrace-XXXXXX`, global `ns_cookie1/ns_cookie2`, `struct test_ftracer`, and per-tracer callbacks `process_line`, `destructor`, `expecting_more`.
- Core implementation: mounts tracefs, creates `instances/ksft-*`, disables trace options, sizes buffers, spawns a cancellable reader thread that feeds lines to client code, and performs a timed final wait for expected events before teardown.
- Dependencies/integration: used indirectly through `test_setup_tracing()` and `setup_aolib_ftracer()`. Requires kernel support for tracefs and namespace cookies.
- Risks/study notes: thread cancellation and destructor ordering are subtle; error handling mostly records failures for later reporting rather than aborting immediately. The saved-line buffer is fixed-size, so noisy traces can overflow into “too many lines” behavior.
