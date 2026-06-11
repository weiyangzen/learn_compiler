# Research: sources/bpf-next/kernel/workqueue.c

Source group: `group-003955-88d36578bbe9`
Grouped report: `Docs/researches/groups/group-003955-88d36578bbe9_research.md`

## `sources/bpf-next/kernel/workqueue.c`
Purpose: core Linux workqueue implementation for deferred execution in process or BH/softirq context. This file owns worker-pool lifecycle, queueing/cancel/flush APIs, concurrency management, unbound affinity/topology handling, rescuer logic for reclaim-safe queues, sysfs exposure, freezer integration, CPU hotplug, and watchdog diagnostics.

Important symbols/configuration:
- Core types: `worker_pool`, `pool_workqueue`, `workqueue_struct`, `wq_node_nr_active`, `wq_flusher`, `wq_device`.
- Pool/worker state: `enum worker_pool_flags`, `enum worker_flags`, `enum work_cancel_flags`, `enum pool_workqueue_stats`.
- Public/system queues exported here: `system_wq`, `system_unbound_wq`, `system_highpri_wq`, `system_bh_wq`, `system_dfl_wq`, etc.
- Queueing/cancellation APIs: `queue_work_on()`, `queue_work_node()`, `queue_delayed_work_on()`, `mod_delayed_work_on()`, `queue_rcu_work()`, `flush_work()`, `flush_delayed_work()`, `cancel_work_sync()`, `disable_work_sync()`, `destroy_workqueue()`.
- Allocation/configuration APIs: `alloc_workqueue_noprof()`, `devm_alloc_workqueue_noprof()`, `apply_workqueue_attrs()`, `workqueue_set_max_active()`, `workqueue_set_min_active()`.
- Runtime knobs via module params/sysfs: `cpu_intensive_thresh_us`, `cpu_intensive_warning_thresh`, `power_efficient`, `cache_shard_size`, `debug_force_rr_cpu`, `default_affinity_scope`, watchdog params, global unbound `cpumask`.
- Compile-time feature branches materially change behavior: `CONFIG_PREEMPT_RT`, `CONFIG_WQ_CPU_INTENSIVE_REPORT`, `CONFIG_SYSFS`, `CONFIG_SMP`, `CONFIG_FREEZER`, `CONFIG_WQ_WATCHDOG`, `CONFIG_LOCKDEP`, `CONFIG_DEBUG_OBJECTS_WORK`.

Dependencies:
- Heavy kernel integration: scheduler hooks (`wq_worker_running/sleeping/tick`), timers, RCU, kthreads, cpumasks/topology, hotplug, lockdep, sysfs/device model, debug objects, softirq/BH, freezer, NUMA, housekeeping, KVM pause detection.
- Uses `workqueue_internal.h` for `struct worker` and scheduler hook declarations.
- Uses tracepoints from `trace/events/workqueue.h`.

Integration role:
- This is the implementation backing `<linux/workqueue.h>` semantics. Most external callers interact only through exported APIs and `work_struct`/`delayed_work`.
- `pool_workqueue` is the bridge from user-visible `workqueue_struct` to execution `worker_pool`.
- Bound pools enforce per-CPU concurrency; unbound queues map CPUs to pools via affinity pods and per-node `nr_active`.
- Rescue workers (`WQ_MEM_RECLAIM`) provide forward progress when worker creation may deadlock under memory pressure.
- Early/late init path is staged: `workqueue_init_early()`, `workqueue_init()`, `workqueue_init_topology()`.

Risks:
- Extremely lock- and memory-ordering-sensitive: comments around `set_work_pool_and_clear_pending()`, `pwq_tryinc_nr_active()`, and flush/cancel paths show correctness depends on specific barriers and lock nesting.
- Queue/cancel races are subtle; `try_to_grab_pending()` and barrier insertion must preserve linked-work and flush semantics.
- CPU hotplug and unbound affinity changes can temporarily alter locality or disable concurrency management (`POOL_DISASSOCIATED`).
- Ordered/unbound workqueues rely on plugged/unplugged pwq transitions; changing `max_active` or attrs incorrectly would break ordering.
- Some features are context-restricted: BH vs threaded workers, flush from reclaim paths, delayed-work destruction caveat in `destroy_workqueue()`.

Study notes:
- Read around `__queue_work()`, `process_one_work()`, `pwq_tryinc_nr_active()/pwq_dec_nr_active()`, and flush/cancel helpers first; they define the main state machine.
- The file documents field ownership with lock annotations (`L`, `WQ`, `PW`, `PR`, etc.); these are essential for reviewing any change.
- Topology-aware unbound behavior is implemented late in the file through pod types (`CPU`, `SMT`, `CACHE`, `CACHE_SHARD`, `NUMA`, `SYSTEM`), not in the hot queueing path.
