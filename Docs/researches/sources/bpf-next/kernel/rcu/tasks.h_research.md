# Research: sources/bpf-next/kernel/rcu/tasks.h

Source group: `group-003928-f3c425513a98`
Grouped report: `Docs/researches/groups/group-003928-f3c425513a98_research.md`

## `sources/bpf-next/kernel/rcu/tasks.h`
Houses most of the generic and flavor-specific implementation for Tasks RCU under `CONFIG_TASKS_RCU_GENERIC`, including classic Tasks RCU, rude Tasks RCU, self-tests, callback queuing, barrier handling, GP kthreads, stall reporting, and the `CONFIG_TASKS_TRACE_RCU` mapping to `SRCU_FAST`.

Important symbols and configuration:
- Core generic types are `struct rcu_tasks_percpu` and `struct rcu_tasks`. They combine per-CPU segmented callback queues, barrier state, GP sequencing (`tasks_gp_seq`), a GP kthread, and flavor-specific function pointers (`gp_func`, `pregp_func`, `pertask_func`, `holdouts_func`, `postgp_func`).
- `DEFINE_RCU_TASKS(...)` instantiates a flavor with percpu storage and default parameters.
- Runtime knobs via module params: `rcu_task_stall_timeout`, `rcu_task_stall_info`, `rcu_task_stall_info_mult`, `rcu_task_enqueue_lim`, `rcu_task_contend_lim`, `rcu_task_collapse_lim`, `rcu_task_lazy_lim`, and `rcu_tasks_lazy_ms`.
- Generic callback machinery: `cblist_init_generic()`, `call_rcu_tasks_generic()`, `rcu_tasks_need_gpcb()`, `rcu_tasks_invoke_cbs()`, `rcu_tasks_one_gp()`, `rcu_tasks_kthread()`, `synchronize_rcu_tasks_generic()`, `rcu_barrier_tasks_generic()`.
- Classic Tasks RCU uses tasklist scanning via `rcu_tasks_wait_gp()`, `rcu_tasks_pertask()`, `rcu_tasks_postscan()`, `check_all_holdout_tasks()`, `rcu_tasks_postgp()`, and exit-path hooks `exit_tasks_rcu_start()` / `exit_tasks_rcu_finish()`.
- Rude Tasks RCU uses `schedule_on_each_cpu()` in `rcu_tasks_rude_wait_gp()` to force quiescent states.
- `CONFIG_TASKS_TRACE_RCU` bypasses the generic engine and simply exposes `DEFINE_SRCU_FAST(rcu_tasks_trace_srcu_struct)`.

Dependencies and integration:
- Depends on `rcu_segcblist.h` and broader RCU APIs such as `wait_rcu_gp_state()`, `synchronize_rcu()`, `get_state_synchronize_rcu()`, and `poll_state_synchronize_rcu()`.
- Integrates with the scheduler/task model: it scans `for_each_process_thread()`, uses `task_struct` fields like `on_rq`, `nvcsw`, per-task holdout state, idle-task checks, and CPU affinity/housekeeping.
- Initial setup is split between `tasks_cblist_init_generic()` during early init and `rcu_init_tasks_generic()` / `rcu_spawn_tasks_*_kthread()` later.

Risks and tricky areas:
- Classic Tasks RCU correctness relies on specific scheduler and exit-path properties, especially the split handling of tasks leaving the tasklist. The comments around `rcu_tasks_postscan()` and `rcu_tasks_postgp()` are essential.
- Callback queue scaling is adaptive: enqueue/dequeue limits can expand to per-CPU or collapse back to CPU 0. That logic crosses normal locking with RCU-style publish/observe (`smp_store_release`, `smp_load_acquire`) and is easy to regress.
- Stall reporting and self-tests are compiled conditionally and may affect boot/debug behavior without affecting core semantics.
- This header is implementation-heavy; despite the `.h` suffix it effectively contains major runtime code paths.

Study notes:
- Best mental model: one generic callback engine plus flavor-specific GP acquisition logic.
- For classic Tasks RCU, understand the sequence `pregp -> task scan -> holdout draining -> postgp synchronize_rcu`.
- For trace Tasks RCU, note that the visible implementation is intentionally minimal because semantics are delegated to SRCU-fast elsewhere.
