# Research: sources/bpf-next/lib/test_workqueue.c

Source group: `group-003984-1a345d8979cb`
Grouped report: `Docs/researches/groups/group-003984-1a345d8979cb_research.md`

## `sources/bpf-next/lib/test_workqueue.c`
Purpose: benchmark module for `queue_work()` throughput and enqueue latency on an unbound sysfs-visible workqueue while sweeping workqueue affinity scopes.

Important symbols/configuration: module params `nr_threads` and `wq_items` size the benchmark; `bench_scopes[]` lists scopes written to `/sys/bus/workqueue/devices/bench_wq/affinity_scope`; `run_bench()` creates one kthread per online CPU/thread, times `queue_work()` calls, waits for completion, aggregates latencies, and reports throughput plus p50/p90/p95 enqueue latency.

Dependencies/integration: depends on `WQ_UNBOUND | WQ_SYSFS`, kernel file I/O (`filp_open`, `kernel_write`) to mutate sysfs affinity, kthreads, completions, sorting, and workqueue flushing.

Risks: benchmark validity depends on sysfs affinity-scope availability and permissions at runtime; file-write failures abort a scope run. Measured latency is enqueue cost only, not work execution duration, because the work function just completes a per-thread completion.

Study notes: this is a subsystem microbenchmark, not a correctness test. The central experiment is how `affinity_scope` affects `pool->lock` contention and queueing cost under parallel enqueue load.
