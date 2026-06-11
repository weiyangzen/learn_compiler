# Research: sources/bpf-next/kernel/rcu/srcutree.c

Source group: `group-003928-f3c425513a98`
Grouped report: `Docs/researches/groups/group-003928-f3c425513a98_research.md`

## `sources/bpf-next/kernel/rcu/srcutree.c`
Implements hierarchical SRCU (“sleepable RCU”) for the Tree RCU configuration: `srcu_struct` initialization, reader accounting, grace-period state machine, callback queuing/invocation, polling APIs, barriers, and diagnostics. It supports dynamic sizing from a simple per-CPU layout to a combining-tree layout (`SRCU_SIZE_SMALL` to `SRCU_SIZE_BIG`) to trade memory for scalability.

Important symbols and configuration:
- Module params tune behavior at runtime: `exp_holdoff`, `counter_wrap_check`, `convert_to_big`, `big_cpu_lim`, `small_contention_lim`, `srcu_retry_check_delay`, `srcu_max_nodelay_phase`, `srcu_max_nodelay`.
- Initialization path is split across `init_srcu_struct_data()`, `init_srcu_struct_nodes()`, and `init_srcu_struct_fields()`. Static instances are lazily finalized by `check_init_srcu_struct()`.
- Reader fast paths are `__srcu_read_lock()` / `__srcu_read_unlock()` and NMI-safe variants. Ordering relies on the documented barriers `B`, `C`, `D`, `E`.
- GP machinery centers on `srcu_gp_start()`, `srcu_advance_state()`, `srcu_gp_end()`, `process_srcu()`, and `srcu_reschedule()`.
- Callback flow is `__call_srcu()` -> `srcu_gp_start_if_needed()` -> per-CPU `rcu_segcblist` enqueue/advance/accelerate -> `srcu_invoke_callbacks()`.
- Public APIs exported here include `init_srcu_struct*`, `cleanup_srcu_struct`, `call_srcu`, `synchronize_srcu*`, polling helpers, `srcu_barrier`, `srcu_expedite_current`, and torture/debug helpers.

Dependencies and integration:
- Depends heavily on generic RCU helpers from `rcu.h` and segmented callback lists from `rcu_segcblist.h`.
- Uses per-CPU storage, raw spinlocks, workqueues, timers, `irq_work`, completions, and mutexes from core kernel infrastructure.
- Integrates with module lifecycle via the notifier at the end of the file so module-scoped static `srcu_struct`s get percpu allocation and cleanup.
- `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_NEED_SRCU_NMI_SAFE`, and `CONFIG_MODULES` materially change behavior and exported entry points.

Risks and tricky areas:
- Memory-ordering is central: GP correctness depends on the paired barriers around reader counters and GP sequence updates. Any refactor around `srcu_flip()` or `srcu_readers_active_idx_check()` is high risk.
- Static SRCU lazy init is intentionally racy-looking but synchronized via `srcu_gp_seq_needed`; missing the acquire/release pairing would break first-use safety.
- The small-to-big transition is multi-phase and partially asynchronous. Callers touching `mynode` or tree state must respect `srcu_size_state`.
- Cleanup is intentionally conservative: if callbacks, readers, or GPs are still active, the code warns and leaks instead of tearing down unsafely.

Study notes:
- Read this as three subsystems: reader counters, GP sequencing, and callback segmentation.
- The most important invariants are “old readers counted on both indexes must drain” and “callback acceleration must not overrun GP sequencing”.
- `srcu_should_expedite()` and `srcu_expedite_current()` are policy layers on top of the core GP engine, not separate synchronization mechanisms.
