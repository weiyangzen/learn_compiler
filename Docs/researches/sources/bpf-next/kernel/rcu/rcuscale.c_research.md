# Research: sources/bpf-next/kernel/rcu/rcuscale.c

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/rcu/rcuscale.c`
Purpose: module-based scalability/performance test harness for multiple RCU flavors, plus optional `kfree_rcu()` stress tests.

Important symbols/configuration: module/torture params such as `gp_async`, `gp_exp`, `holdoff`, `minruntime`, `nreaders`, `nwriters`, `shutdown_secs`, `writer_holdoff*`, `kfree_rcu_test*`. The `struct rcu_scale_ops` vtable abstracts flavors (`rcu`, `srcu`, `srcud`, optional tasks variants). Main workers are `rcu_scale_reader()` and `rcu_scale_writer()`, with init/cleanup via `rcu_scale_init()`/`rcu_scale_cleanup()`.

Dependencies: torture framework, RCU/SRCU APIs, optional task-RCU APIs from `rcu.h`, kthreads, scheduler controls, per-CPU affinity, linked lists for async-GP freelists, and optional lazy-RCU helpers.

Integration role: built only with `CONFIG_RCU_SCALE_TEST`; used to benchmark grace-period throughput/latency and stress async/expedited paths. The kfree mode separately measures RCU-backed deferred frees and optionally validates lazy callback timing.

Risks: intentionally intrusive test code: can force poweroff on completion, pins threads to CPUs, elevates writer scheduling priority, and assumes torture environment semantics. Async GP mode depends on `gp_async_max` freelist accounting; failures here skew measurements or stall completion. Some flavor ops are optional, so unsupported combinations degrade or warn rather than providing exact semantics.

Study notes: the ops table is the key abstraction; once understood, most of the file is generic harness logic. Separate the normal GP writer benchmark path from the `kfree_rcu_test` path, which has different metrics and its own self-test for lazy callbacks.
