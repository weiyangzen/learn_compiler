# Research: sources/bpf-next/kernel/rcu/tree_nocb.h

Source group: `group-003930-241651623231`
Grouped report: `Docs/researches/groups/group-003930-241651623231_research.md`

## `sources/bpf-next/kernel/rcu/tree_nocb.h`
- Purpose: Implements Tree RCU no-CB offload support under `CONFIG_RCU_NOCB_CPU`. It moves callback queuing, grace-period waiting, and callback invocation off selected CPUs onto `rcuog/*` GP kthreads and `rcuo*/*` CB kthreads, with optional lazy/deferred wakeups and runtime CPU offload toggling.
- Important symbols/configuration: `rcu_nocb_mask`, `rcu_nocb_poll`, boot params `rcu_nocbs`/`rcu_nocb_poll`, `nocb_nobypass_lim_per_jiffy`, `rcu_nocb_gp_stride`, lazy mode pieces under `CONFIG_RCU_LAZY` (`LAZY_FLUSH_JIFFIES`, `lazy_len`, shrinker hooks). Core helpers are `rcu_nocb_try_bypass()`, `rcu_nocb_do_flush_bypass()`, `__call_rcu_nocb_wake()`, `nocb_gp_wait()`, `nocb_cb_wait()`, and runtime toggles `rcu_nocb_cpu_offload()` / `rcu_nocb_cpu_deoffload()`.
- Dependencies: Heavily relies on `struct rcu_data`, `struct rcu_node`, segmented callback lists (`rcu_segcblist_*`, `rcu_cblist_*`), raw spinlocks, swait queues, timers, kthreads, cpumasks, hotplug locking, and tracing hooks like `trace_rcu_nocb_wake()`.
- Integration role: This is the RCU callback-offload engine for nohz/full-isolation use cases. `call_rcu_nocb()` is the enqueue front-end, GP kthreads scan/advance callback state and wait on node grace-period queues, CB kthreads run `rcu_do_batch()`, and boot/runtime setup wires per-CPU state, kthreads, and CPU membership.
- Risks: Locking and state transitions are intricate. Correctness depends on IRQ state, stable offload-state reads, ordering between `nocb_lock`/`nocb_bypass_lock`/`nocb_gp_lock`, and careful wake-vs-timer decisions so callbacks are not stranded on `->nocb_bypass`. Offload/deoffload paths are rare but sensitive because they combine `rcu_barrier()`, kthread park/unpark, list mutation, and hotplug assumptions.
- Study notes: Follow the enqueue path first: `call_rcu_nocb()` -> `rcu_nocb_try_bypass()` -> direct `cblist` enqueue or bypass enqueue -> wake/deferred wake. Then trace GP-side scanning in `nocb_gp_wait()` and CB-side execution in `nocb_cb_wait()`. The `#else` stub block is useful: it shows which APIs must exist even when no-CB support is compiled out.
