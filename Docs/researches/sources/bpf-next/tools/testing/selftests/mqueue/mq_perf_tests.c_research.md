# Research: sources/bpf-next/tools/testing/selftests/mqueue/mq_perf_tests.c

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mqueue/mq_perf_tests.c`
- Purpose: performance-oriented mqueue benchmark/stress tool with two modes: one-shot benchmarking and continuous cache-thrashing workloads pinned to chosen CPUs.
- Important symbols/config: CLI via `popt`; global tuning of `msg_max`, `msgsize_max`, `RLIMIT_MSGQUEUE`, and `nice`; signal-driven cleanup in `shutdown()` plus `SIGUSR1` worker termination; worker threads `fake_cont_thread()`, `cont_thread()`, and `perf_test_thread()`; macros `do_send_recv()` and `drain_queue()` implement tight benchmark loops.
- Dependencies/integration: built as a selftest binary but behaves like a benchmark harness; depends on root, POSIX mqueues, pthread affinity APIs, popt, and realtime library support.
- Risks/study notes: it deliberately raises limits to extremes (`RLIM_INFINITY`, maximum writable proc values) and pins threads to CPUs, so it is intrusive by design; continuous mode is intended for interference experiments rather than pass/fail regression testing.
