# Research: sources/bpf-next/lib/test_objpool.c

Source group: `group-003984-1a345d8979cb`
Grouped report: `Docs/researches/groups/group-003984-1a345d8979cb_research.md`

## `sources/bpf-next/lib/test_objpool.c`
Purpose: stress/performance and lifecycle test for the lockless object pool (`linux/objpool.h`) in both synchronous reuse mode and asynchronous refcount/RCU-driven teardown mode.

Important symbols/configuration: `struct ot_test` defines each scenario (sync/async, object size, duration, bulk counts, hrtimer cadence); `ot_bulk_sync()` and `ot_bulk_async()` are the hot paths; `g_testcases[]` enumerates normal, hrtimer, overrun, and async cases for compact and vmalloc-sized objects.

Dependencies/integration: uses objpool APIs, per-CPU state, kthreads, hrtimers, RCU, completions, and explicit memory-accounting wrappers (`ot_kzalloc` / `ot_kfree`) to report leaks by allocator type.

Risks: concurrency-heavy and timing-sensitive; async mode relies on `call_rcu()` plus worker-visible `stop` propagation before pool finalization. The module intentionally returns `-EAGAIN` from init so it unloads after running.

Study notes: this file is both a correctness and contention harness. Focus on `ot_start_sync()` vs `ot_start_async()` to understand the two lifecycle models, and on `ot_mem_report()` to see how it detects leaked control structures.
