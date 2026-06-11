# Research: sources/bpf-next/tools/testing/selftests/perf_events/sigtrap_threads.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/perf_events/sigtrap_threads.c`
Purpose: tests per-thread inherited breakpoint perf events delivering `SIGTRAP` to all threads, including attribute modification and stress cases. Important symbols: shared `ctx`, `TEST_SIG_DATA`, `make_event_attr()`, `sigtrap_handler()`, worker `test_thread()`, and tests `remain_disabled`, `enable_event`, `modify_and_enable_event`, `signal_stress`, `signal_stress_with_disable`. Dependencies/integration: uses `PERF_TYPE_BREAKPOINT`, `inherit_thread`, `remove_on_exec`, `sigtrap`, `sig_data`, pthread barriers, and `PERF_EVENT_IOC_MODIFY_ATTRIBUTES`. Risks/study notes: correctness depends on atomic bookkeeping in signal context; `ctx.tids_want_signal` is a sum/subtraction trick, so it is a sanity check rather than a precise set representation.
