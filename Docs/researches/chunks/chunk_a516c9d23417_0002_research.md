# Chunk Research: chunk_a516c9d23417_0002

Source: `sources/linux/kernel/sched/core.c`
Line range: 9877-11236

## Scope Summary

This chunk covers the tail of the scheduler cgroup control-file implementation, task/debug dump helpers, the exported nice-weight tables, the `sched_update_nr_running` trace wrapper, `CONFIG_SCHED_MM_CID` concurrency-ID management, and the `sched_change_begin()` / `sched_change_end()` helper pair used while changing task scheduling properties.

The first visible line is the end of `tg_get_cfs_burst()` from the preceding chunk, so the CFS bandwidth getter/setter context begins just before this range.

## APIs and Entry Points

### CFS and Group Bandwidth Cgroup APIs

- `normalize_cfs_quota(struct task_group *tg, struct cfs_schedulable_data *d)` normalizes a task-group quota/period pair to the internal ratio used for hierarchical CFS bandwidth feasibility.
- `tg_cfs_schedulable_down(struct task_group *tg, void *data)` is the downward visitor for `walk_tg_tree()`. It computes and stores `tg->cfs_bandwidth.hierarchical_quota`, enforcing parent/child quota constraints differently for cgroup v1 and cgroup v2.
- `__cfs_schedulable(struct task_group *tg, u64 period, u64 quota)` builds temporary schedulability data, converts nanoseconds to microseconds for finite quota, enters an RCU read section, and walks the task-group tree.
- `cpu_cfs_stat_show()` prints legacy CFS bandwidth stats: `nr_periods`, `nr_throttled`, `throttled_time`, optional schedstat `wait_sum`, `nr_bursts`, and `burst_time`.
- `throttled_time_self()` sums each possible CPU's `tg->cfs_rq[i]->throttled_clock_self_time` with `READ_ONCE()`.
- `cpu_cfs_local_stat_show()` prints legacy local CFS throttled time.
- `tg_bandwidth()` abstracts bandwidth reads. With `CONFIG_CFS_BANDWIDTH`, it calls CFS getters; otherwise it reads the sched_ext bandwidth fields under `tg->scx`.
- `tg_set_bandwidth()` is the shared bandwidth setter for legacy `cpu.cfs_*` and cgroup v2 `cpu.max` / `cpu.max.burst`. It validates root-group exclusion, usec-to-nsec overflow, period/quota lower and upper bounds, and burst constraints, then updates CFS bandwidth and sched_ext bandwidth.
- `cpu_period_read_u64()`, `cpu_quota_read_s64()`, `cpu_burst_read_u64()` expose bandwidth fields to cgroup control files.
- `cpu_period_write_u64()`, `cpu_quota_write_s64()`, `cpu_burst_write_u64()` preserve the other bandwidth fields, normalize negative quota to `RUNTIME_INF`, and call `tg_set_bandwidth()`.
- `cpu_period_quota_print()` and `cpu_period_quota_parse()` implement the cgroup v2 `cpu.max` textual format: finite quota or `max`, plus an optional period.
- `cpu_max_show()` and `cpu_max_write()` bind the parser/printer to `cpu.max`.

### RT, Weight, Idle, and Cgroup File Registration APIs

- RT group cgroup handlers map `rt_runtime_us` and `rt_period_us` reads/writes onto `sched_group_*rt*()` helpers.
- `rt_group_sched` is a static key controlled by the boot parameter `rt_group_sched=` through `setup_rt_group_sched()`.
- `cpu_rt_group_init()` adds legacy RT cftypes only if RT group scheduling is enabled.
- `cpu_idle_read_s64()` and `cpu_idle_write_s64()` expose task-group idle state. Writes update both fair group scheduling through `sched_group_set_idle()` and sched_ext through `scx_group_set_idle()` on success.
- `cpu_weight_read_u64()` / `cpu_weight_write_u64()` expose cgroup v2 `cpu.weight`, translating between cgroup weight scale and scheduler load weights.
- `cpu_weight_nice_read_s64()` / `cpu_weight_nice_write_s64()` expose `cpu.weight.nice`, mapping to the nearest nice value using `sched_prio_to_weight[]`.
- `cpu_legacy_files[]` registers legacy CPU controller files such as `shares`, `idle`, `cfs_period_us`, `cfs_quota_us`, `cfs_burst_us`, `stat`, `stat.local`, and utilization clamp files when configured.
- `cpu_files[]` registers cgroup v2 files such as `weight`, `weight.nice`, `idle`, `max`, `max.burst`, and utilization clamp files when configured.
- `cpu_extra_stat_show()` and `cpu_local_stat_show()` provide cgroup v2 extra and local stat callbacks for `cpu_cgrp_subsys`.
- `cpu_cgrp_subsys` wires scheduler cgroup lifecycle callbacks, attach hooks, stats callbacks, legacy files, default hierarchy files, early initialization, and threaded-cgroup support.

### Debug, Weight Tables, and Trace Wrapper

- `dump_cpu_task(int cpu)` dumps the current task for a CPU. In hard IRQ context on the local CPU, it prefers register dumping through `get_irq_regs()` and `show_regs()`. Otherwise it tries `trigger_single_cpu_backtrace(cpu)` and falls back to `sched_show_task(cpu_curr(cpu))`.
- `sched_prio_to_weight[40]` maps nice levels -20 through +19 to scheduler load weights.
- `sched_prio_to_wmult[40]` stores precomputed inverse weights used to avoid repeated division.
- `call_trace_sched_update_nr_running(struct rq *rq, int count)` calls the exported tracepoint wrapper `trace_sched_update_nr_running_tp()`.

### MM CID APIs

Under `CONFIG_SCHED_MM_CID`, this chunk implements process-wide concurrency identifier management for rseq `mm_cid`.

- `__mm_update_max_cids()` calculates `max_cids = min(opt_cids + opt_cids / 4, num_possible_cpus())`, where `opt_cids = min(nr_cpus_allowed, users)`.
- `mm_cid_calc_pcpu_thrs()` calculates the threshold for switching back from per-CPU ownership to per-task ownership.
- `mm_update_max_cids()` updates `max_cids`, clears deferred-update state, decides whether owner mode must switch, flips `MM_CID_ONCPU` and `MM_CID_TRANSIT` when needed, and publishes the transition with `smp_mb()`.
- `mm_update_cpus_allowed()` grows the per-mm allowed CPU superset after affinity changes, updates max CID constraints, and queues deferred work when a wider affinity mask should force a switch back to per-task mode.
- `mm_cid_complete_transit()` publishes transition completion after fixups with a memory barrier.
- `mm_cid_transit_to_task()` and `mm_cid_transit_to_cpu()` mark task or CPU CID ownership as temporary by setting `MM_CID_TRANSIT`.
- `mm_cid_fixup_cpus_to_tasks()` walks possible CPUs under each CPU runqueue lock and converts/drops CPU-owned CIDs during a switch to task ownership.
- `mm_cid_fixup_task_to_cpu()` and `mm_cid_fixup_tasks_to_cpus()` convert or drop task-owned CIDs during a switch to CPU ownership.
- `sched_mm_cid_add_user()` activates a task's MM CID state, links it into `mm->mm_cid.user_list`, increments `users`, and requests a mode check.
- `sched_mm_cid_fork()` is the fork/reactivation entry point. It handles first-user allocation, normal per-task allocation, and both directions of mode transition.
- `sched_mm_cid_remove_user()` deactivates a task, clears a transition bit, drops its CID, removes it from the user list, decrements `users`, and requests a mode check.
- `__sched_mm_cid_exit()` performs the shared non-last-user exit bookkeeping and validates that the resulting transition is a switch back to task ownership in the current mm.
- `sched_mm_cid_exit()` is the public exit/deactivation entry point. It serializes with `mm_cid.mutex`, handles last-user and non-last-user cases, runs fixups when needed, and synchronizes pending irq/work items when the last user exits.
- `sched_mm_cid_before_execve()` deactivates MM CID allocation across exec.
- `sched_mm_cid_after_execve()` reactivates MM CID allocation after exec if the task has an mm.
- `mm_cid_work_fn()` handles deferred affinity-triggered switches in process context.
- `mm_cid_irq_work()` bridges from IRQ work to regular work because work scheduling cannot be done while holding `mm_cid.lock`.
- `mm_init_cid()` initializes all per-mm CID state, locks, work items, user list, allowed-CPU mask, and CID bitmap.

When `CONFIG_SCHED_MM_CID` is disabled, this chunk provides empty stubs for `mm_update_cpus_allowed()` and `sched_mm_cid_fork()`.

### Scheduler Change APIs

- `sched_change_begin(struct task_struct *p, unsigned int flags)` records a per-CPU `sched_change_ctx`, updates the runqueue clock if needed, invokes class `switching_from` / `switched_from` callbacks for class changes, captures queued/running state, optionally captures old priority, dequeues the task, and removes it as current if needed.
- `sched_change_end(struct sched_change_ctx *ctx)` restores a task after its scheduling properties have been changed, invokes class `switching_to` / `switched_to`, re-enqueues or sets it as current, calls `prio_changed()` for non-class changes, and handles rescheduling/preemption consequences for class promotions or degradations.

## Control Flow

### CFS Bandwidth Feasibility

`tg_set_cfs_bandwidth()` from the preceding chunk calls `__cfs_schedulable()`, which converts finite period/quota from nanoseconds to microseconds and walks the full task-group tree. `tg_cfs_schedulable_down()` computes each group's normalized quota. Root groups are treated as unlimited. For non-root groups, the visitor compares the group quota with its parent's `hierarchical_quota`:

- On cgroup v2, unlimited children inherit the parent quota, and finite children are clamped by finite parents.
- On cgroup v1, unlimited children inherit the parent quota, but finite children exceeding a finite parent cause `-EINVAL`.

The final per-group `hierarchical_quota` is then available to scheduler paths that need to know whether a task is constrained by its own group or an ancestor.

### Bandwidth Cgroup File Writes

Each bandwidth write path reads the currently configured companion fields, substitutes only the user-written field, and calls `tg_set_bandwidth()`. `tg_set_bandwidth()` rejects invalid values before mutating CFS or sched_ext state. When CFS bandwidth is configured, `tg_set_cfs_bandwidth()` is called first; sched_ext is updated only if the CFS update succeeds or if CFS bandwidth support is absent.

For cgroup v2 `cpu.max`, `cpu_max_write()` first preserves the current burst value, parses quota and optionally period, then delegates to the same setter. It returns either an error or the original byte count.

### Cgroup Registration

Compile-time feature blocks populate `cpu_legacy_files[]`, `rt_group_files[]`, and `cpu_files[]`. `cpu_cgrp_subsys` then exposes these arrays to the cgroup core. RT legacy files are added later by `cpu_rt_group_init()` because they depend on the runtime `rt_group_sched` static key.

### MM CID Mode Switching

The MM CID code uses two ownership modes:

- Per-task ownership, with CIDs stored in `task_struct::mm_cid.cid`.
- Per-CPU ownership, with CIDs stored in `mm->mm_cid.pcpu[cpu].cid` and tagged with `MM_CID_ONCPU`.

Mode switches are two-phase. `mm_update_max_cids()` flips `MM_CID_ONCPU` and sets `MM_CID_TRANSIT`, then a fixup pass walks either tasks or CPUs to convert/drop stale ownership. `mm_cid_complete_transit()` clears the transition bit only after fixups are complete.

Fork increases `mm_cid.users` and may switch to per-CPU ownership if users exceed `max_cids`. Exit decreases users and may switch back to task ownership if users drops below `pcpu_thrs`. Affinity changes only grow the per-mm CPU superset and may queue deferred work to switch back to task ownership.

### Scheduler Property Changes

The `sched_change` flow is:

1. Caller holds the relevant runqueue lock.
2. `sched_change_begin()` snapshots task state and removes the task from class/runqueue visibility.
3. Caller mutates scheduling policy, priority, class, uclamp, deadline, or related fields.
4. `sched_change_end()` restores queued/current state and notifies the old or new class as required.

This gives policy-changing code a common way to make the scheduler temporarily unaware of the task while mutable fields are inconsistent.

## State and Data Mutations

- `cfs_bandwidth.hierarchical_quota` is recomputed for each task group during bandwidth feasibility walks.
- CFS bandwidth stats are read from `struct cfs_bandwidth`; local throttled time is summed from per-CPU `cfs_rq` state.
- Bandwidth writes may mutate CFS bandwidth state in the preceding `tg_set_cfs_bandwidth()` implementation and sched_ext state via `scx_group_set_bandwidth()`.
- Idle and weight writes mutate fair group scheduling state and sched_ext state on success.
- `cpu_cgrp_subsys` registers callback pointers and file tables that the cgroup core uses after scheduler initialization.
- `sched_prio_to_weight[]` and `sched_prio_to_wmult[]` are global constant tables used by nice/weight calculations across scheduler code.
- MM CID state mutates:
  - `mm->mm_cid.max_cids`
  - `mm->mm_cid.mode`
  - `mm->mm_cid.nr_cpus_allowed`
  - `mm->mm_cid.users`
  - `mm->mm_cid.pcpu_thrs`
  - `mm->mm_cid.update_deferred`
  - `mm->mm_cid.user_list`
  - `mm->mm_cid.pcpu[cpu].cid`
  - task-local `t->mm_cid.active`, `t->mm_cid.cid`, and list node state
  - the per-mm CID bitmap reached through `mm_cidmask(mm)`
- `sched_change_begin()` and `sched_change_end()` use a per-CPU `struct sched_change_ctx`; the context records task pointer, original scheduler class, flags, queued/running state, and old priority.
- `sched_change_end()` may update `rq->next_class` after class promotion and may call `resched_curr()` after class degradation.

## Dependencies

### Local and Prior-Chunk Dependencies

- `tg_get_cfs_period()`, `tg_get_cfs_quota()`, `tg_get_cfs_burst()`, and `tg_set_cfs_bandwidth()` are defined immediately before or at the boundary of this chunk.
- `to_ratio()`, `RUNTIME_INF`, CFS bandwidth structures, and `MAX_BW` are defined outside this range.
- `cpu_shares_read_u64()`, `cpu_shares_write_u64()`, `tg_weight()`, utilization-clamp cgroup handlers, and cgroup lifecycle callbacks are defined earlier in `core.c`.
- `walk_tg_tree()` and `tg_nop()` are declared/defined earlier in scheduler headers/core.
- `root_task_group` is declared earlier in this file.

### Cross-File Dependencies

- Cgroup APIs: `struct cftype`, `struct cgroup_subsys`, `seq_css()`, `of_css()`, `cgroup_subsys_on_dfl()`, and `cgroup_add_legacy_cftypes()`.
- Fair scheduler group APIs: `sched_group_set_shares()` and `sched_group_set_idle()` in fair scheduler code.
- RT group APIs: `sched_group_set_rt_runtime()`, `sched_group_rt_runtime()`, `sched_group_set_rt_period()`, and `sched_group_rt_period()` in RT scheduler code.
- sched_ext APIs: `scx_group_set_weight()`, `scx_group_set_idle()`, and `scx_group_set_bandwidth()`.
- RSEQ/MM CID helper definitions from scheduler headers: `MM_CID_UNSET`, `MM_CID_ONCPU`, `MM_CID_TRANSIT`, `cid_on_cpu()`, `cid_on_task()`, `cid_in_transit()`, `cid_to_cpu_cid()`, `cpu_cid_to_cid()`, `cid_to_transit_cid()`, `cid_from_transit_cid()`, `mm_get_cid()`, `mm_unset_cid_on_task()`, and `mm_drop_cid_on_cpu()`.
- `mm_cpus_allowed()` and `mm_cidmask()` are provided by mm type helpers.
- `rseq_sched_set_ids_changed()` and `task_mm_cid()` connect this CID state to user-visible rseq state.
- `sched_change_begin()` / `sched_change_end()` depend on scheduler class callbacks including `switching_from`, `switched_from`, `switching_to`, `switched_to`, `get_prio`, `prio_changed`, and `wakeup_preempt`.
- Runqueue helpers used by scheduler change flow include `task_rq()`, `update_rq_clock()`, `task_on_rq_queued()`, `task_current_donor()`, `dequeue_task()`, `put_prev_task()`, `enqueue_task()`, `set_next_task()`, `sched_class_above()`, and `resched_curr()`.

## Risks and Edge Cases

- The line range begins in the middle of `tg_get_cfs_burst()`, so a merged report must include the preceding getter context to avoid presenting line 9877 as a standalone function body.
- CFS bandwidth feasibility intentionally differs between cgroup v1 and v2. Treating the v2 clamping behavior as equivalent to v1 rejection would change user-visible cgroup semantics.
- `cpu_cfs_stat_show()` reads aggregate CFS bandwidth counters without taking the CFS bandwidth lock in this chunk. These stats should be treated as diagnostic snapshots, not fully serialized accounting records.
- `throttled_time_self()` uses `READ_ONCE()` per CPU but does not lock each runqueue. It avoids torn/compiler-optimized reads, but it can still report a concurrently changing total.
- `tg_set_bandwidth()` relies on validation before converting microseconds to nanoseconds. Any future caller that bypasses it and writes CFS/sched_ext bandwidth directly would need to duplicate overflow and bound checks.
- Negative legacy quota values are accepted as unlimited because `cpu_quota_write_s64()` maps any `quota_us < 0` to `RUNTIME_INF`. That is intentional legacy ABI behavior.
- `cpu_period_quota_parse()` allows `cpu.max` writes that omit the period; the caller must initialize `*period_us_p` with the current period before parsing, which `cpu_max_write()` does.
- `cpu_weight_nice_read_s64()` selects the closest nice value by walking `sched_prio_to_weight[]` until the delta stops decreasing. The table's monotonic order is a functional dependency.
- `cpu_weight_nice_write_s64()` uses `array_index_nospec()` after bounds checks; removing either part would weaken the speculative-safety pattern.
- MM CID mode switching depends on strict locking and memory ordering. `mm_update_max_cids()` and `mm_cid_complete_transit()` use barriers to order mode visibility against runqueue-lock-protected fixups.
- `mm_get_cid()` spins until a CID is available. Correctness depends on transition fixups and CID drops making progress; broken fixup locking could turn contention into a live lock.
- `mm_update_cpus_allowed()` only grows the per-mm CPU mask. A later affinity shrink does not reduce `nr_cpus_allowed`, so max/threshold calculations are conservative after historical wider affinity.
- Remote access to per-CPU CID storage is guarded by the target CPU's runqueue lock in the fixup paths. Bypassing that lock would race with schedule-in/schedule-out CID handoff.
- Deferred affinity work is split between IRQ work and normal work because `mm_cid.lock` can nest under `rq->lock`. Calling `schedule_work()` directly from that locked path risks lock inversion through wakeup paths.
- `sched_mm_cid_exit()` synchronizes pending work only for the last MM CID user. Non-last-user paths rely on the mutex/lock/fixup protocol instead.
- `sched_change_ctx` is per-CPU storage. Nested `sched_change_begin()` calls on the same CPU would overwrite the active context; callers must use the guard pattern non-recursively.
- `sched_change_begin()` requires the runqueue lock to be held and assumes the task's runqueue remains the one being manipulated across the begin/end sequence.
- Class changes require matched `DEQUEUE_CLASS` / `ENQUEUE_CLASS` flag semantics. `sched_change_end()` warns if the class changed without the class flag.

## Unresolved Cross-Chunk References

- The complete implementation of `tg_set_cfs_bandwidth()` and the CFS bandwidth getter trio begins before this chunk and should be covered by the adjacent prior chunk.
- The cgroup task-group lifecycle functions assigned into `cpu_cgrp_subsys` are defined earlier in `core.c` and are not re-described here beyond their callback roles.
- Utilization clamp cgroup handlers referenced from `cpu_legacy_files[]` and `cpu_files[]` are defined earlier in `core.c`.
- Fair, RT, and sched_ext group update implementations are outside this chunk and determine the side effects after the cgroup handlers call them.
- MM CID schedule-in/schedule-out fast paths are inline in `kernel/sched/sched.h`, not in this chunk. This chunk implements transitions and lifecycle management that those fast paths consume.
- External call sites for MM CID lifecycle include fork, exit, exec, rseq user updates, and affinity changes outside this line range.
- `sched_change_begin()` / `sched_change_end()` are consumed by scheduler syscall code and sched_ext paths outside this chunk; this chunk defines the mechanism, not every property mutation performed between begin and end.
