# Chunk Research: chunk_aa45e9d287df_0001

Source path: `sources/linux/kernel/sched/fair.c`
Line range: 1-9420

## Scope

This chunk covers the beginning of Linux's CFS/EEVDF fair scheduling class implementation through the task-pick and yield paths. It includes scheduler tunables, load-weight arithmetic, group-scheduling hierarchy helpers, EEVDF virtual-time and augmented rb-tree operations, runtime accounting, NUMA balancing and memory migration policy, PELT load/utilization propagation, task/group reweighting, CFS bandwidth throttling, enqueue/dequeue and delayed-dequeue handling, hrtick support, CPU utilization and capacity fitting helpers, wakeup CPU selection, energy-aware placement, migration bookkeeping, wakeup preemption, task selection, fair-server integration, and yield operations.

The chunk ends immediately after the introductory comment for "Fair scheduling class load-balancing methods"; the load-balancer implementation and final `DEFINE_SCHED_CLASS(fair)` table are outside this chunk.

## APIs And Entry Points

Visible non-static or externally relevant APIs in this chunk include:

- `sched_init_granularity()`: initializes scaled scheduler tunables from normalized values.
- `arch_asym_cpu_priority()`: weak architecture hook used by asymmetric packing code, defaulting to lower CPU IDs as higher priority.
- `sched_update_scaling()`: rescales normalized sysctl values after tunable scaling changes.
- `avg_vruntime()`, `entity_eligible()`, `__pick_root_entity()`, `__pick_first_entity()`, and `__pick_last_entity()`: core CFS/EEVDF entity tree and virtual-time helpers used inside and outside this chunk.
- `init_entity_runnable_average()` and `post_init_entity_util_avg()`: initialize a sched entity's PELT averages at task/group creation and after fork.
- `update_curr_common()`: lets other classes account runtime against `rq->donor->se`.
- NUMA balancing exports under `CONFIG_NUMA_BALANCING`: `task_numa_group_id()`, `should_numa_migrate_memory()`, `task_numa_free()`, `task_numa_fault()`, and `init_numa_balancing()`.
- `set_task_rq_fair()`: called from `set_task_rq()` before CPU assignment changes to age/move PELT timestamps.
- `__setparam_fair()`: updates nice-derived priority and custom CFS slice from `sched_attr`.
- CFS bandwidth exports under `CONFIG_CFS_BANDWIDTH`: `cfs_bandwidth_usage_inc()`, `cfs_bandwidth_usage_dec()`, `__refill_cfs_bandwidth_runtime()`, `init_cfs_throttle_work()`, `unthrottle_cfs_rq()`, `init_cfs_bandwidth()`, `start_cfs_bandwidth()`, and `cfs_task_bw_constrained()`.
- Wake and placement callbacks implemented here for the fair class: `select_task_rq_fair()`, `migrate_task_rq_fair()`, `task_dead_fair()`, `set_cpus_allowed_fair()`, `wakeup_preempt_fair()`, `pick_next_task_fair()`, `fair_server_init()`, `put_prev_task_fair()`, `yield_task_fair()`, and `yield_to_task_fair()`.
- CPU-utilization helpers exported to other scheduler subsystems: `cpu_util_cfs()`, `cpu_util_cfs_boost()`, `effective_cpu_util()`, and `sched_cpu_util()`.

Important static helpers include `calc_delta_fair()`, `update_curr()`, `place_entity()`, `enqueue_entity()`, `dequeue_entity()`, `enqueue_task_fair()`, `dequeue_task_fair()`, `pick_eevdf()`, `pick_task_fair()`, `set_next_entity()`, `put_prev_entity()`, `entity_tick()`, `select_idle_sibling()`, `find_energy_efficient_cpu()`, and the CFS bandwidth throttle/unthrottle machinery.

## Tunables And Static Configuration

- `sysctl_sched_tunable_scaling` controls base-slice scaling using none, linear, or log2 online-CPU scaling. Scaling is capped at 8 CPUs in `get_update_sysctl_factor()`.
- `sysctl_sched_base_slice` and `normalized_sysctl_sched_base_slice` define the EEVDF request size / base preemption granularity. The default is 700000 ns.
- `sysctl_sched_migration_cost` gates some wakeup-preemption decisions, especially `WF_SYNC` handling.
- `sysctl_sched_cfs_bandwidth_slice` controls the per-cfs_rq quota transfer slice when CFS bandwidth is enabled.
- NUMA balancing sysctls in this chunk configure scan period min/max, scan size, scan delay, hot-page threshold, and promotion rate limit.
- `fits_capacity()` and `capacity_greater()` encode fixed comparison margins for utilization-vs-capacity and capacity-vs-capacity tests.
- Static per-CPU cpumasks are allocated for load balancing and wakeup placement (`load_balance_mask`, `select_rq_mask`, `should_we_balance_tmpmask`); their deeper load-balance usage is outside this chunk.
- Optional static keys include `sched_smt_present` for SMT idle-core logic and `__cfs_bandwidth_used` for CFS bandwidth fast-path disabling.

## Major Control Flow

### Load Weight And Time Scaling

`update_load_add()`, `update_load_sub()`, and `update_load_set()` mutate `struct load_weight` and invalidate inverse weights. On 32-bit builds, `__update_inv_weight()` and `__calc_delta()` use fixed-point reciprocal multiplication to compute weighted runtime without overflowing; on 64-bit builds, `__calc_delta()` uses direct `(delta * weight) / lw->weight`. `calc_delta_fair()` normalizes actual runtime into virtual runtime based on entity weight.

Scheduler tunable scaling flows from `sched_init_granularity()` to `update_sysctl()`, which multiplies normalized tunables by the current scaling factor. `sched_update_scaling()` performs the reverse update when sysctl scaling changes.

### Group Scheduling Hierarchy

With `CONFIG_FAIR_GROUP_SCHED`, `for_each_sched_entity()` walks from a task entity through parent group entities. `list_add_leaf_cfs_rq()` and `list_del_leaf_cfs_rq()` maintain `rq->leaf_cfs_rq_list` so child cfs_rqs appear before parents. The temporary `rq->tmp_alone_branch` pointer lets bottom-up enqueues connect newly active branches in hierarchy order.

`find_matching_se()` lifts two entities to the same hierarchy depth and then to sibling entities in a common `cfs_rq`, allowing preemption comparisons between tasks from different task groups. Idle policy checks are hierarchical: task entities use `task_has_idle_policy()`, while group entities derive idleness from `group_cfs_rq(se)->idle`.

Without group scheduling, these helpers collapse to single-level stubs, and the root `rq->cfs` is the only `cfs_rq`.

### EEVDF Virtual Time And Entity Tree

This chunk implements the augmented rb-tree used by EEVDF:

- Entities are ordered by virtual deadline (`entity_before()`).
- Each tree node tracks `min_vruntime`, `min_slice`, and `max_slice` over its subtree using `min_vruntime_cb`.
- `cfs_rq->zero_vruntime`, `sum_w_vruntime`, `sum_weight`, and optional `sum_shift` track the weighted-average virtual runtime in relative form.
- `avg_vruntime()` computes and advances the weighted average, including `cfs_rq->curr` if it is still on-rq.
- `entity_lag()` computes clamped virtual lag for an entity. The clamp is based on max slice plus one tick.
- `update_entity_lag()` stores lag at dequeue, with special handling for delayed dequeue so negative lag cannot become more negative while the task is being retained.
- `vruntime_eligible()` checks eligibility without losing precision to division; 64-bit builds use `__int128` when available or overflow-aware multiplication otherwise.

`__enqueue_entity()` adds an entity to the rb-tree and the virtual-time sums. `__dequeue_entity()` removes it from both. `pick_eevdf()` selects the earliest-deadline eligible entity, using the augmented `min_vruntime` values to prune ineligible subtrees. It can honor `cfs_rq->next` as a buddy when eligible, and it can protect the current task's slice through `vprot`.

Slice protection is handled by `set_protect_slice()`, `update_protect_slice()`, `protect_slice()`, and `cancel_protect_slice()`. With `RUN_TO_PARITY`, protection is based on the smallest slice in the queue; otherwise it is limited by the normalized base slice.

### Runtime Accounting And Current Entity Updates

`update_se()` computes delta execution from `rq_clock_task(rq)` and `se->exec_start`. For task entities, proxy execution means the runtime is charged to the currently running task (`rq->curr`) while cgroup CPU time is charged to the donor task represented by `se`. For group entities, runtime is accumulated on the group entity itself.

`update_curr()`:

- Commits elapsed runtime through `update_se()`.
- Advances `curr->vruntime` with `calc_delta_fair()`.
- Calls `update_deadline()` to refresh the EEVDF deadline when the entity consumed its request.
- Updates the fair deadline server through `dl_server_update()`.
- Charges CFS bandwidth with `account_cfs_rq_runtime()`.
- Lazily requests reschedule when the current entity exhausted its request or lost slice protection.

`update_curr_fair()` updates the cfs_rq for `rq->donor->se`, which is important because donor and actual `rq->curr` can diverge under proxy execution.

### Statistics

The schedstat helpers update wait-start, wait-end, sleeper enqueue, and execution maximum statistics only when `schedstat_enabled()`. Dequeue sleep accounting records interruptible or uninterruptible sleep/block start timestamps from the task state, with an explicit race note against TTWU.

`update_stats_curr_start()` initializes `se->exec_start` whenever an entity becomes current. `set_next_entity()` records wait end, removes the entity from the tree if it was queued, applies slice protection for first selection, sets `cfs_rq->curr`, and updates slice-max stats.

### NUMA Balancing

Under `CONFIG_NUMA_BALANCING`, this chunk implements most automatic NUMA balancing logic:

- Scan-period helpers use RSS and `sysctl_numa_balancing_scan_size` to compute scan windows, minimum scan period, startup scan period, and maximum scan period.
- `struct numa_group` aggregates per-node private/shared memory and CPU fault statistics for related tasks.
- RCU helpers (`deref_task_numa_group()`, `deref_curr_numa_group()`) encode the allowed locking contexts for reading `p->numa_group`.
- Fault accounting helpers index the per-task and per-group fault arrays by stat type, node, and privacy.
- `task_weight()` and `group_weight()` score a task or group for a node, optionally including nearby-node scores for non-direct NUMA topologies.
- Memory-tiering paths use folio access timestamps, free-space thresholds, per-node promotion candidate counters, and adaptive hot thresholds to decide whether to promote slow-memory pages.
- `should_numa_migrate_memory()` handles first/private/shared faults, memoryless nodes, tiered-memory hot/cold filtering, cpupid validation, active-node hysteresis, and group CPU-vs-memory-fault ratios.
- `task_numa_migrate()` compares candidate destination nodes/CPUs, optionally swaps tasks, respects cpusets/allowed masks, and uses `migrate_task_to()` or `migrate_swap()`.
- `task_numa_placement()` decays and rotates fault windows, updates group totals under `numa_group->lock`, computes the preferred node, and adapts the scan period.
- `task_numa_group()` creates or joins `numa_group` instances when shared faults imply task relationships.
- `task_numa_work()` performs the expensive VMA/PTE scanning in task-work context, marks pages `PROT_NONE` through `change_prot_numa()`, skips unsuitable VMAs, tracks per-VMA PID activity, bounds scan overhead, and advances `mm->numa_scan_offset`.
- `task_tick_numa()` schedules NUMA work based on task runtime rather than wall time.

If NUMA balancing is disabled, the tick/enqueue/dequeue/update hooks become stubs.

### PELT Load, Utilization, And Group Propagation

This chunk includes the fair-class side of PELT accounting after including `pelt.h`:

- `enqueue_load_avg()` and `dequeue_load_avg()` adjust cfs_rq load averages using `__update_sa()`, which clamps sums to remain compatible with averages.
- `update_cfs_rq_load_avg()` decays cfs_rq averages and folds removed task averages from `cfs_rq->removed`.
- `attach_entity_load_avg()` aligns a migrating or newly attached entity's PELT period with the destination cfs_rq, recomputes sums, adds util/runnable/load, propagates group runnable sum, and triggers cpufreq utilization updates.
- `detach_entity_load_avg()` removes the same contributions.
- `update_load_avg()` coordinates entity aging, cfs_rq decay, group propagation, attach/detach operations, and task-group load updates.
- `sync_entity_load_avg()` ages a dequeued entity against its cfs_rq's last update time without taking the previous rq lock.
- `remove_entity_load_avg()` records a dying/nonqueued entity's averages in `cfs_rq->removed` for later lock-safe folding.

Group scheduling adds:

- `calc_group_shares()` and `update_cfs_group()` to approximate task-group shares from per-cfs_rq instantaneous load and PELT load average.
- `update_tg_load_avg()` and `clear_tg_load_avg()` to maintain `tg->load_avg` by differential updates.
- `update_tg_cfs_util()`, `update_tg_cfs_runnable()`, and `update_tg_cfs_load()` to propagate child cfs_rq PELT changes into parent group entities.
- `propagate_entity_load_avg()` and `skip_blocked_update()` for group-entity blocked-load propagation.

`migrate_se_pelt_lag()` estimates missed PELT aging when a task migrates from an idle CPU whose rq clock may be stale. It uses idle rq/cfs clocks and throttled PELT-clock offsets to avoid inflating util after migration.

### Reweighting And Entity Placement

`rescale_entity()` preserves lag and relative deadline across weight changes. `reweight_entity()` updates current runtime, computes lag relative to `avg_vruntime()`, temporarily converts deadline/protection to relative form, removes the entity from load/tree state if needed, rescales, updates `se->load` and PELT load average, then re-adds state.

`place_entity()` positions an entity on enqueue. If `PLACE_LAG` is enabled and stored lag exists, it inflates lag to compensate for the new entity's effect on weighted-average virtual time. Very heavy entities can request a `zero_vruntime` adjustment to reduce overflow risk in `sum_w_vruntime`. It then sets `se->vruntime`, optionally restores a relative deadline, applies half-slice initial placement for new entities, and computes `se->deadline = se->vruntime + calc_delta_fair(slice, se)`.

### Enqueue, Dequeue, Delayed Dequeue, And Picking

`enqueue_entity()` updates current runtime, attaches/updates PELT, refreshes group shares, places the entity, updates `cfs_rq->load` and counts, handles migrated exec-start reset, updates stats, inserts into the rb-tree unless it is current, marks `se->on_rq`, and activates leaf cfs_rq state when the queue transitions from empty to non-empty. It also unfreezes PELT clock state when a throttled cfs_rq becomes runnable again.

`dequeue_entity()` updates current runtime and buddies, optionally delays a sleeping ineligible entity if `DELAY_DEQUEUE` is enabled, detaches PELT when migrating, updates runnable/group state, stores lag, converts deadline to relative form for non-sleeping dequeues when enabled, removes from tree and load counts, returns unused CFS runtime, updates group shares, clears delayed state if this is a delayed dequeue, and freezes idle/throttled PELT clock state when the cfs_rq becomes empty.

Delayed dequeue is represented by `se->sched_delayed`. `set_delayed()` and `clear_delayed()` adjust hierarchical runnable counts for task entities while leaving queued counts intact. `requeue_delayed_entity()` refreshes lag, re-places the entity if its lag changed, updates PELT, and clears delayed status. `pick_next_entity()` may dequeue a delayed entity and return `NULL`, forcing callers to retry.

`enqueue_task_fair()` walks entity hierarchy, handles previously throttled tasks, updates root util-est before schedutil updates, handles delayed requeue, applies I/O-wait cpufreq kick, enqueues missing hierarchy levels, propagates group slices upward from child min slices, updates hierarchical runnable/queued/idle counts, starts the fair deadline server on first queued entity, increments `rq->nr_running`, updates overutilized status, and updates hrtick.

`dequeue_entities()` is the hierarchy-aware counterpart that can stop early when `dequeue_entity()` delays an entity. It decrements hierarchical counts, records throttle clocks for throttled hierarchy dequeues, avoids dequeuing a parent that still has other load, may set a next buddy for sleeping children, subtracts root runnable count, and calls `__block_task()` when completing a delayed task block.

`dequeue_task_fair()` handles throttled tasks specially, updates utilization estimates on sleep, and delegates hierarchy work to `dequeue_entities()`.

### CFS Bandwidth Throttling

With `CONFIG_CFS_BANDWIDTH`, this chunk implements per-task-group quota accounting:

- `__refill_cfs_bandwidth_runtime()` refills a group's global runtime with quota and burst limits.
- `assign_cfs_rq_runtime()` transfers runtime from task-group bandwidth to a per-cfs_rq `runtime_remaining`.
- `account_cfs_rq_runtime()` subtracts execution and reschedules when runtime cannot be extended.
- `throttle_cfs_rq()` queues a cfs_rq on `cfs_b->throttled_cfs_rq`, walks the task-group tree to increment `throttle_count`, freezes PELT clocks as needed, and marks the cfs_rq throttled.
- `unthrottle_cfs_rq()` clears throttled state, accounts throttled time, removes the cfs_rq from throttled lists, walks the hierarchy upward to decrement throttle counts, reenqueues limbo tasks, restores leaf cfs_rq list membership, and reschedules idle CPUs if work is available.
- `throttle_cfs_rq_work()` handles the case where a current userspace-returning task needs to be removed from a throttled hierarchy later through task work.
- `enqueue_throttled_task()` can fast-path a task into a target throttled cfs_rq's limbo list unless it is current, avoiding a documented group-node race.
- `dequeue_throttled_task()` handles follow-up dequeue/migration/blocking of a limbo task.
- `distribute_cfs_runtime()` walks throttled cfs_rqs, grants just enough runtime to unthrottle where possible, and uses async cross-CPU callbacks for remote runqueues.
- Period and slack hrtimers (`sched_cfs_period_timer()`, `sched_cfs_slack_timer()`) refill quota, distribute runtime, and deactivate when idle.
- CPU hotplug callbacks update runtime enablement and unthrottle offline runqueues.

When bandwidth is disabled, all these hooks reduce to stubs and `task_is_throttled()` always returns false.

### Hrtick And Overutilization

`hrtick_start_fair()` schedules a high-resolution tick at the current entity's virtual deadline, scaled back to real time and adjusted for IRQ utilization. `hrtick_update()` arms hrtick when fair hrtick is enabled, there is more than one queued entity, and no fair hrtick is already active.

Overutilization for energy-aware scheduling is represented by `rq->rd->overutilized`. `cpu_overutilized()` tests CFS util against CPU capacity and rq `UCLAMP_MAX`. `check_update_overutilized_status()` sets the root-domain flag when a CPU becomes overutilized, but new tasks skip this check on their first enqueue to avoid premature EAS fallback from synthetic initial util.

### Capacity, Utilization, And Uclamp

`get_actual_cpu_capacity()` subtracts hardware load average and cpufreq pressure from architectural capacity. `util_fits_cpu()` checks whether a utilization and uclamp min/max fit a CPU, distinguishing normal fit, uclamp-min-only misfit (`-1`), and no fit. `task_fits_cpu()` applies that to a task's estimated utilization.

`cpu_util()` computes CFS util for a CPU, optionally with runnable boosting, optional simulated removal/addition of a migrating or waking task, and optional UTIL_EST maxing. `cpu_util_without()` discounts a task from its current CPU. `effective_cpu_util()` combines CFS, RT, DL, DL bandwidth, IRQ/steal pressure, and rq uclamp constraints into a frequency-selection utilization. `sched_cpu_util()` is a simple wrapper using current CFS util.

`update_misfit_status()` uses capacity fitting and `p->max_allowed_capacity` to set `rq->misfit_task_load` for asymmetric capacity balancing.

### Wakeup CPU Selection And Energy-Aware Placement

The wakeup placement path is rooted at `select_task_rq_fair()`:

- For TTWU wakeups, `record_wakee()` updates waker/wakee flip stats.
- If `WF_CURRENT_CPU` is valid, the current CPU is returned directly.
- If the root domain is not overutilized, `find_energy_efficient_cpu()` tries energy-aware placement.
- If the wake is not "wide", wake-affine logic can select between current and previous CPUs.
- If a sched-domain balance flag applies, the slow path calls `sched_balance_find_dst_cpu()`.
- Otherwise TTWU uses `select_idle_sibling()`, and non-TTWU falls back to `new_cpu`.

Wake-affine logic includes `wake_affine_idle()` for immediate idle/cache-affine cases and `wake_affine_weight()` for weighted load comparisons. `wake_wide()` uses flip-frequency heuristics to avoid over-consolidating M:N wakeup patterns.

Idle sibling selection checks target, previous CPU, per-CPU kthread stacking, recent-used CPU, asymmetric capacity domains, SMT siblings/cores, cluster domains, LLC domains, and uclamp/capacity fit. `select_idle_cpu()` throttles scan cost using `sd->shared->nr_idle_scan`; SMT builds maintain `has_idle_cores` through `__update_idle_core()`.

Energy-aware placement uses:

- `energy_env` to carry task busy time, performance-domain busy time, and capacity.
- `eenv_task_busy_time()`, `eenv_pd_busy_time()`, `eenv_pd_max_util()`, and `compute_energy()` to model Energy Model costs.
- `find_energy_efficient_cpu()` to compare the previous CPU and the max-spare-capacity CPU of each performance domain, respecting allowed CPUs, sched-domain span, uclamp hints, actual capacity pressure, and task estimated util.

### Migration, Affinity, Preemption, Pick, And Yield

`migrate_task_rq_fair()` removes PELT contribution when a task is not already on-rq migrating, estimates idle PELT lag, clears `se->avg.last_update_time` so the destination attaches it, and resets NUMA scan period on cross-node moves.

`task_dead_fair()` first completes delayed dequeue for a dying delayed task under rq lock, then removes PELT load. `set_task_max_allowed_capacity()` caches the highest asymmetric capacity available in the task's affinity mask. `set_cpus_allowed_fair()` applies common affinity state and refreshes that cache.

`wakeup_preempt_fair()` compares the current donor entity with the waking entity after aligning group hierarchy. It handles idle-vs-non-idle policy, normal-policy restrictions, throttled wakees, already-rescheduled tasks, `PREEMPT_SHORT`, `NEXT_BUDDY`, `WF_SYNC` migration-cost thresholding, EEVDF picking, run-to-parity slice protection updates, and lazy reschedule. `set_next_buddy()` walks the hierarchy and nominates non-idle entities as `cfs_rq->next`.

`pick_task_fair()` repeatedly descends from root cfs_rq through group cfs_rqs using `pick_next_entity()`, updating current runtime and checking runtime throttling at each level. If throttling occurred, it arranges task-work throttling for the selected task.

`pick_next_task_fair()` integrates with the core scheduler. With group scheduling and a previous fair task, it avoids full hierarchy churn by only putting/setting entities until the old and new paths meet at a common cfs_rq. If no fair task is available, it invokes `sched_balance_newidle()` when allowed and retries if new work arrived. `fair_server_pick_task()` and `fair_server_init()` adapt the fair pick path for deadline server execution.

`put_prev_task_fair()` walks hierarchy and returns each current entity to its cfs_rq. `yield_task_fair()` updates current runtime and, if the current entity is eligible, forfeits the rest of its virtual slice by setting `vruntime` to `deadline` and refreshing the deadline. `yield_to_task_fair()` nominates the target as next buddy and then yields the current donor.

## State Mutated In This Chunk

Important global/static state:

- Fair tunables: `sysctl_sched_tunable_scaling`, `sysctl_sched_base_slice`, `normalized_sysctl_sched_base_slice`, `sysctl_sched_migration_cost`, CFS bandwidth slice, and NUMA balancing sysctls.
- Optional static keys: `sched_smt_present` and `__cfs_bandwidth_used`.
- Per-CPU cpumask work buffers for selection and load balancing.
- No-hz common state (`nohz`) is declared in this chunk but mostly used by later load-balancing code.

Per-`rq` state:

- `rq->cfs` counters and averages, `rq->donor`, `rq->curr`, `nr_running`, `misfit_task_load`, `next_balance`, fair-server state, cfs bandwidth CSD list, leaf cfs_rq list, `tmp_alone_branch`, NUMA running/preferred counters, idle-core metadata through domain shared state, and root-domain overutilized flag.

Per-`cfs_rq` state:

- Load weight, `nr_queued`, hierarchical runnable/queued/idle counters, `curr`, `next`, rb-tree `tasks_timeline`, virtual-time sums (`zero_vruntime`, `sum_w_vruntime`, `sum_weight`, `sum_shift`), PELT averages and removed-load accumulator, task-group load contribution, group propagation fields, throttling flags/counters/clocks/lists/runtime, and leaf-list membership.

Per-`sched_entity` state:

- Weight/inverse weight, vruntime, deadline, slice/custom-slice flag, relative-deadline flag, virtual lag, protection point, rb-node augmented minima/maxima, PELT averages, runnable state, delayed state, exec timestamps, sum runtime, parent/cfs_rq linkage, depth, and group-node list membership.

Per-task state:

- Nice priority, throttled state and throttle-node/task-work, NUMA preferred node, NUMA scan period/retry/sequence, NUMA fault arrays/locality counters, NUMA group pointer, NUMA migration/page counters, wakee flip tracking, recent used CPU, max allowed capacity, sched statistics, and PELT util-est state.

Per-task-group / bandwidth state:

- `tg->shares`, `tg->load_avg`, `tg->cfs_rq[]`, `tg->se[]`, `tg->cfs_bandwidth` quota/runtime/burst/period/timers/throttled list/hierarchical quota, and group idle state.

MM/VMA/folio/page state touched by NUMA balancing:

- `mm->numa_next_scan`, `mm->numa_scan_seq`, `mm->numa_scan_offset`, per-VMA `numab_state`, PTE protection through `change_prot_numa()`, folio last cpupid/access time, pgdat promotion counters/thresholds, and node page-state counters.

## Dependencies

This chunk depends on scheduler core definitions in `sched.h`, PELT helpers from `pelt.h`, schedstat helpers from `stats.h`, and autogroup/group scheduling definitions from `autogroup.h`.

External scheduler/core dependencies include:

- Runqueue locking, rq clocks, task state transitions, `add_nr_running()`, `sub_nr_running()`, `resched_curr_lazy()`, `put_prev_set_next_task()`, `__block_task()`, `task_rq_lock()`, `task_current_donor()`, proxy-execution donor semantics, class callbacks, sched domains, root domains, affinity contexts, uclamp, deadline server APIs, RT/DL utilization APIs, nohz/tick APIs, and core-scheduling cookie checks.
- Topology/capacity helpers: `arch_scale_cpu_capacity()`, `capacity_of()`, `cpu_smt_mask()`, `cpus_share_cache()`, `cpus_share_resources()`, sched-domain shared state, asymmetric capacity lists, cpufreq pressure, hardware pressure, and energy model/performance-domain data.
- Cgroup/task-group infrastructure: `task_group`, `task_groups`, `walk_tg_tree_from()`, bandwidth quota constants, group shares, root task group, and CPU hotplug active masks.
- Memory-management APIs for NUMA balancing: RSS, mmap read locking, VMA iteration, VMA policy/migratability/accessibility helpers, hugetlb and mixed-map filtering, PTE NUMA protection changes, folio cpupid/access-time operations, memory tiers, pgdat/zone watermarks, node state/distance helpers, cpusets, and task work.
- Kernel primitives: rbtrees with augmented callbacks, RCU, raw spinlocks, hrtimers, completions via scheduler helpers, atomics/refcounts, static keys, cpumasks, jiffies/time conversions, tracepoints, WARN/BUG checks, and list APIs.

## Risks And Edge Cases

- EEVDF arithmetic is overflow-sensitive. The code uses relative virtual time, `sum_shift`, optional paranoid rebuilding, `__int128`, and overflow fallbacks, but changes to slice size, weights, or zero-vruntime update ordering can reintroduce overflow or eligibility errors.
- `avg_vruntime()` intentionally updates `zero_vruntime` and is called from placement, dequeue, and deadline paths. Calling it in new places can change virtual-time state and affect fairness.
- Delayed dequeue keeps sleeping ineligible entities on-rq. Code that assumes `on_rq` means runnable must distinguish `sched_delayed`, `h_nr_queued`, and `h_nr_runnable`.
- `pick_next_entity()` can return `NULL` after dequeuing a delayed entity. Callers must retry and must not dereference the delayed entity after `dequeue_entities(... DEQUEUE_DELAYED)`.
- Proxy execution makes `rq->donor`, `rq->curr`, and `cfs_rq->curr` easy to confuse. Runtime and cgroup time are intentionally charged to different task identities in `update_se()`.
- Group scheduling list order depends on bottom-up enqueue/dequeue and `tmp_alone_branch`. Throttle/unthrottle during enqueue is explicitly called out as a tricky case.
- PELT attach/detach relies on `avg.last_update_time` being current. Missing a required `update_cfs_rq_load_avg()` before attach/detach can corrupt utilization, cpufreq decisions, and group shares.
- `migrate_se_pelt_lag()` estimates time from idle clocks and deliberately bails out on throttled-clock sentinel state. Incorrect clock pairing can overestimate util after wake/migration.
- NUMA group locking is conditional and mixed with RCU. `task_numa_placement()` updates group stats under `ng->lock`; readers rely on RCU and task/rq lock rules. New accesses must preserve those lifetime assumptions.
- NUMA scanning writes `mm->numa_scan_seq` without exclusive mmap ownership by design. It uses `READ_ONCE()`/`WRITE_ONCE()` but remains statistical, not exact.
- `task_numa_work()` runs in task-work context and can return early for exiting tasks, single-node mems cpusets, scan delay, mmap lock failure, unsuitable VMAs, or zero scan size. Placement code must tolerate missing or stale fault samples.
- Memory-tiering promotion uses global/node counters and adaptive thresholds. Rate-limit math and `cmpxchg()` windows can make decisions approximate under concurrency.
- CFS bandwidth has multiple asynchronous paths: period timer, slack timer, remote CSD unthrottle, and task-work throttle. List membership (`throttled_list`, `throttled_csd_list`, `throttled_limbo_list`) must stay consistent across rq and bandwidth locks.
- `enqueue_throttled_task()` documents a race involving current tasks, group moves, and `se->group_node`; bypassing its current-task exclusion could corrupt `rq->cfs_tasks`.
- `sched_cfs_period_timer()` can double period/quota/burst after repeated overruns to avoid precision loss. Users of bandwidth values must tolerate this mutation.
- `util_fits_cpu()` returns three states, not boolean. Callers that treat negative as true or false incorrectly can mishandle uclamp-min-only misfits.
- Energy-aware placement depends on valid performance-domain and sched-domain RCU pointers and skips forked/no-util tasks. It may return the previous CPU even when a later slow-path balance would pick differently.
- Wakeup preemption intentionally avoids preempting for `WF_FORK`, delayed wakees, batch/idle policies, or existing need-resched state. Changes to buddy selection can affect latency and EEVDF fairness.
- The chunk boundary occurs before load-balancing implementation, so helpers declared or referenced here cannot be fully evaluated for balance-time invariants in this chunk alone.

## Unresolved Cross-Chunk References

- The load-balancing section starts at the end of this chunk, but its implementation is outside the range. Unresolved functions/types include `sched_balance_find_dst_group()`, `sched_balance_newidle()`, `sched_balance_rq()`, active balance, nohz idle balance, blocked-load updates, and the rest of the fair class load-balancing machinery.
- `task_h_load()` is forward-declared and used for NUMA migration, misfit detection, wake-affine weighting, and CPU load discounting; its implementation is outside this chunk.
- `sched_balance_find_dst_cpu()` calls `sched_balance_find_dst_group()`, whose idlest-group selection logic is not visible here.
- Final fair-class registration (`DEFINE_SCHED_CLASS(fair)`) is outside this chunk, so the complete mapping from these helpers to `struct sched_class` callbacks is unresolved here.
- Several callbacks referenced here are scheduler-core or class-crossing helpers defined elsewhere: `put_prev_set_next_task()`, `__put_prev_set_next_dl_server()`, `dl_server_*()`, `__block_task()`, `migrate_task_to()`, `migrate_swap()`, and nohz/tick balancing hooks.
- NUMA balancing relies on memory-management functions not defined here, including `change_prot_numa()`, `folio_xchg_last_cpupid()`, `folio_xchg_access_time()`, `vma_migratable()`, `vma_policy_mof()`, and memory-tier helpers.
- PELT internals such as `___update_load_avg()`, `__update_load_avg_se()`, `__update_load_avg_cfs_rq()`, and `get_pelt_divider()` come from `pelt.h` and are not expanded in this chunk.
