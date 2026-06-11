# Research: sources/bpf-next/kernel/async.c

Source group: `group-003897-e4dd596e4a79`
Grouped report: `Docs/researches/groups/group-003897-e4dd596e4a79_research.md`

## `sources/bpf-next/kernel/async.c`
- Purpose: generic asynchronous boot-time work scheduler with ordering enforced by monotonic “cookies” and domain-scoped synchronization.
- Important symbols/config: `async_cookie_t next_cookie`, `MAX_WORK`, `ASYNC_COOKIE_MAX`, default domain `async_dfl_domain`, global/domain pending lists, and `async_wq`. Scheduling entry points are `async_schedule_node_domain()`, `async_schedule_node()`, and `async_schedule_dev_nocall()`. Synchronization uses `async_synchronize_cookie_domain()` and `async_synchronize_full_domain()`.
- Dependencies: unbound workqueues, wait queues, spinlocks, atomic counters, NUMA-aware `queue_work_node()`, and `current_wq_worker()` for `current_is_async()`.
- Integration role: lets init code defer independent work while later synchronizing before externally visible ordering points. Domains allow finer-grained barriers than a global flush.
- Risks: fallback-to-synchronous execution on allocation pressure or `MAX_WORK` overflow changes timing semantics and can hide latency bugs. Ordering depends on list insertion and `lowest_in_progress()` rather than task completion counters alone. `next_cookie` is global and monotonic but not domain-specific.
- Study notes: the core lifecycle is schedule -> work runs -> remove from pending lists -> wake waiters. The visible ordering guarantee is provided by callers choosing the right synchronization point, not by the worker itself.
