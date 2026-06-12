# Chunk Research: chunk_5038e5aec5ea_0002

Source path: `sources/linux/kernel/sched/fair.c`
Line range: 9421-14312

## Scope

This chunk covers the back half of the CFS/fair scheduling implementation. It starts in the load-balancer design commentary, defines the scheduler-domain group classification machinery, implements task detachment/attachment for load balancing, maintains blocked-load and NOHZ idle-balancing state, handles active load balancing through CPU stopper work, and finishes with the fair scheduling class callbacks, group-scheduling lifecycle functions, debug/stat helpers, and fair-class initialization.

The range is highly connected to earlier CFS code. It relies on runnable-average accounting, enqueue/dequeue, entity selection, bandwidth throttling, NUMA placement, energy awareness, and task wakeup helpers defined before this chunk, while exporting several fair-class and scheduler hooks used by the wider kernel scheduler.

## APIs And Types Defined

Load-balance configuration and data types:

- `max_load_balance_interval`: global upper bound for load-balance interval, updated by `update_max_interval()`.
- `enum fbq_type`: NUMA-aware fallback-busiest-queue classification: `regular`, `remote`, `all`.
- `enum group_type`: ordered load-balance group states, from `group_has_spare` through `group_overloaded`.
- `enum migration_type`: imbalance unit used by a balance pass: load, util, task count, or misfit.
- `LBF_*` flags and `struct lb_env`: per-balance state carrying source/destination runqueues, CPUs, cpumasks, imbalance amount, migration type, loop limits, pinned-task state, and a temporary detached-task list.
- `struct sg_lb_stats` and `struct sd_lb_stats`: per-sched-group and per-sched-domain statistics used to choose the busiest/idlest group and compute imbalance.

Load-balance and migration helpers:

- `task_hot()`: decides whether a candidate task is too cache-hot or core-cookie-incompatible to migrate normally.
- `migrate_degrades_locality()`: NUMA balancing hook that scores whether migration worsens or improves locality; stubbed to `0` without `CONFIG_NUMA_BALANCING`.
- `task_is_ineligible_on_dst_cpu()`: filters EEVDF/PLACE_LAG-ineligible tasks for the destination CFS runqueue.
- `can_migrate_task()`: central migration eligibility gate for delayed dequeues, throttled hierarchies, affinity, per-CPU kthreads, blocked/proxy tasks, currently running tasks, NUMA locality, and cache-hot state.
- `detach_task()`, `detach_one_task()`, `detach_tasks()`, `attach_tasks()`: move candidate tasks out of the source runqueue and attach them to the destination runqueue.
- `task_h_load()`: returns hierarchical task load under group scheduling, or plain `se.avg.load_avg` without group scheduling.

Blocked-load and capacity accounting:

- `cfs_rq_has_blocked_load()`, `others_have_blocked()`, `update_blocked_load_tick()`, `update_has_blocked_load_status()`: NOHZ-common helpers or stubs.
- `__update_blocked_others()`, `__update_blocked_fair()`, `__sched_balance_update_blocked_averages()`, `sched_balance_update_blocked_averages()`: decay blocked RT/DL/IRQ/CFS signals and trigger cpufreq updates when averages change.
- `scale_rt_capacity()`, `update_cpu_capacity()`, `update_group_capacity()`: maintain CPU/group capacity after RT, DL, IRQ, and child-domain capacity effects.
- `check_cpu_capacity()`, `check_misfit_status()`: reduced-capacity and misfit-task tests.

Group and domain selection:

- `group_has_capacity()`, `group_is_overloaded()`, `group_classify()`: classify a group from runnable count, util, capacity, affinity imbalance, misfit, SMT, and asym-packing signals.
- `sched_use_asym_prio()`, `sched_asym()`, `sched_group_asym()`: decide whether asymmetric packing priority should drive migrations.
- `smt_vs_nonsmt_groups()`, `smt_balance()`, `sibling_imbalance()`, `sched_reduced_capacity()`: SMT and sibling-domain balancing helpers.
- `update_sg_lb_stats()`, `update_sd_pick_busiest()`, `fbq_classify_group()`, `fbq_classify_rq()`: collect group statistics and select the best busiest-group candidate.
- `update_sg_wakeup_stats()`, `update_pick_idlest()`, `sched_balance_find_dst_group()`: slow wakeup path helpers for selecting an idlest destination group.
- `update_idle_cpu_scan()`, `update_sd_lb_stats()`, `calculate_imbalance()`, `sched_balance_find_src_group()`, `sched_balance_find_src_rq()`: periodic/newidle balance path for selecting the source group/runqueue and calculating migration amount.

Balancing engines:

- `need_active_balance()`, `asym_active_balance()`, `imbalanced_active_balance()`: decide when passive detach/attach failure should escalate to active balancing.
- `should_we_balance()`: elects whether the current CPU should perform a balance pass for a domain.
- `sched_balance_rq()`: core load-balance operation for one runqueue/domain/idle state.
- `active_load_balance_cpu_stop()`: stopper callback that pushes one running task from the busiest CPU to the target CPU.
- `get_sd_balance_interval()`, `update_next_balance()`, `update_max_interval()`: compute and maintain balance timing.
- `update_newidle_stats()`, `update_newidle_cost()`, `sched_balance_domains()`, `sched_balance_newidle()`, `sched_balance_softirq()`, `sched_balance_trigger()`: periodic and newly-idle load-balance scheduling.

NOHZ idle balancing, when `CONFIG_NO_HZ_COMMON` is enabled:

- `find_new_ilb()`, `kick_ilb()`, `nohz_balancer_kick()`: choose and notify an idle load-balancer CPU.
- `nohz_balance_exit_idle()`, `nohz_balance_enter_idle()`: maintain tick-stopped idle CPU masks and LLC busy CPU counters.
- `update_nohz_stats()`, `_nohz_idle_balance()`, `nohz_idle_balance()`, `nohz_run_idle_balance()`, `nohz_newidle_balance()`: update blocked-load stats and run balancing for tick-stopped idle CPUs.
- Stub versions of several functions are provided when NOHZ common support is disabled.

Fair class callbacks and exported hooks:

- `rq_online_fair()` and `rq_offline_fair()`: runqueue hotplug hooks.
- Under `CONFIG_SCHED_CORE`: `task_tick_core()`, `task_vruntime_update()`, `cfs_prio_less()`, and `task_is_throttled_fair()`. Without core scheduling, `task_tick_core()` is a stub.
- `task_tick_fair()`, `task_fork_fair()`, `prio_changed_fair()`, `switching_from_fair()`, `switched_from_fair()`, `switched_to_fair()`, `set_next_task_fair()`, and helper `__set_next_task_fair()`.
- `init_cfs_rq()`: initializes CFS runqueue RB root, initial virtual runtime, and removed-load lock.
- `get_rr_interval_fair()`: reports the CFS entity slice as an RR interval when the runqueue has CFS load.
- `DEFINE_SCHED_CLASS(fair)`: registers fair scheduling class method pointers.
- `print_cfs_stats()` and, with NUMA balancing, `show_numa_stats()`.
- `init_sched_fair_class()`: allocates per-CPU masks, initializes CFS bandwidth CSD/list state, opens `SCHED_SOFTIRQ`, and initializes NOHZ globals.

Fair group scheduling APIs under `CONFIG_FAIR_GROUP_SCHED`:

- `propagate_entity_cfs_rq()`, `detach_entity_cfs_rq()`, `attach_entity_cfs_rq()`, `detach_task_cfs_rq()`, `attach_task_cfs_rq()`, `task_change_group_fair()`.
- `free_fair_sched_group()`, `alloc_fair_sched_group()`, `online_fair_sched_group()`, `unregister_fair_sched_group()`, `init_tg_cfs_entry()`.
- `sched_group_set_shares()` and `sched_group_set_idle()`, protected by `shares_mutex`, plus internal `__sched_group_set_shares()`.

## Control Flow

Load balancing starts from `sched_balance_trigger()` on scheduler ticks or from `sched_balance_newidle()` as a CPU is about to go idle. `sched_balance_trigger()` skips null domains and inactive CPUs, raises `SCHED_SOFTIRQ` when `rq->next_balance` is due, and calls `nohz_balancer_kick()` so a busy CPU can request idle-load balancing.

`sched_balance_softirq()` first honors pending NOHZ idle-balance work on the local runqueue. If no NOHZ pass consumes the softirq, it updates blocked averages for this CPU and calls `sched_balance_domains()`. `sched_balance_domains()` walks the scheduling-domain hierarchy under RCU, decays newidle cost estimates, checks each domain's balance interval, and invokes `sched_balance_rq()` when the domain is due. It maintains `rq->next_balance` as the earliest next domain balance.

`sched_balance_rq()` is the main balancing state machine:

1. Builds an `lb_env` for destination CPU/runqueue, cpumask, domain, idle state, and an empty detached-task list.
2. Uses `should_we_balance()` to elect a single balancer per group, except that newly-idle CPUs can all attempt balancing if they still have no work.
3. Serializes `SD_SERIALIZE` domains through `sched_balance_running`.
4. Calls `sched_balance_find_src_group()` to compute domain statistics and determine whether an imbalance exists.
5. Calls `sched_balance_find_src_rq()` to pick the best source runqueue inside the selected group.
6. If the source runqueue has more than one task, repeatedly locks it, calls `detach_tasks()`, unlocks it, and then attaches detached tasks to the destination through `attach_tasks()`.
7. Handles `LBF_NEED_BREAK` by dropping and reacquiring locks after migration loop chunks.
8. Handles pinned tasks by redirecting to `env.new_dst_cpu` when possible, marking parent group imbalance when affinity prevented progress, or excluding all-pinned source CPUs from further attempts.
9. If no load moved, increments balance failure stats and may queue `active_load_balance_cpu_stop()` on the source CPU to push a running task.
10. Updates balance intervals, failure counters, and serialized-domain state before returning the number of moved tasks.

`sched_balance_find_src_group()` initializes `sd_lb_stats`, calls `update_sd_lb_stats()`, applies policy filters, and either declares the domain balanced or calls `calculate_imbalance()`. The decision path special-cases misfit, asym-packing, SMT, affinity-imbalanced, and overloaded groups before using average load. It deliberately skips ordinary load balancing when energy-aware placement is active and the root domain is not overutilized.

`update_sd_lb_stats()` iterates sched groups in the domain. For the local group it may refresh capacity through `update_group_capacity()`. For each group, `update_sg_lb_stats()` accumulates load, CFS util, runnable time, runnable task counts, idle CPU count, overutilized flags, NUMA counts, misfit load, asym-packing state, and SMT balance state. `update_sd_pick_busiest()` compares group types first, then type-specific tie-breakers. At root-domain level this pass also updates root-domain overloaded and overutilized indicators.

`calculate_imbalance()` converts the chosen group relationship into `env->migration_type` and `env->imbalance`. Misfit and asym-packing force task migration; SMT and affinity imbalance request one task; spare-capacity cases use either util filling or task-count sibling spreading; overloaded cases calculate load imbalance from busiest/local/average load and group capacity.

Task migration eligibility flows through `can_migrate_task()`. It rejects delayed-dequeued tasks except for load migration, throttled target hierarchies, ineligible PLACE_LAG entities during normal balance attempts, per-CPU kthreads, blocked tasks, affinity-mismatched tasks, current/running donor tasks, hot tasks, and NUMA-locality-regressing tasks. Affinity failures set `LBF_SOME_PINNED`, and may set `LBF_DST_PINNED` with an alternate CPU in the destination group. Active balancing bypasses cache-hot/NUMA hotness once the earlier hard filters pass.

`detach_tasks()` walks the source `cfs_tasks` MRU list from the tail, rotates rejected tasks to the list head, accounts hot-task failures, and subtracts load/util/task units from `env->imbalance` according to `env->migration_type`. Detached tasks are deactivated from the source runqueue, have `set_task_cpu()` applied, and are queued on `env->tasks` until `attach_tasks()` locks the destination runqueue and calls `attach_task()` for each one.

NOHZ idle balancing has a separate kick and execution path. `nohz_balancer_kick()` decides whether blocked-load stats or a full balance is needed based on pending blocked load, due balance time, overloaded local runqueue, reduced capacity, asymmetric packing opportunities, misfit state, and LLC busy counts. `kick_ilb()` picks an idle housekeeping CPU and sets atomic NOHZ flags before issuing an async cross-call. `_nohz_idle_balance()` then walks `nohz.idle_cpus_mask`, updates blocked averages, optionally runs `sched_balance_domains()` for due idle CPUs, tracks `nohz.next_balance`/`next_blocked`, and restores `nohz.has_blocked_load` if unfinished blocked load remains.

Newly-idle balancing in `sched_balance_newidle()` runs with the runqueue lock initially held. It records `idle_stamp`, refuses inactive CPUs or pending wakeups, unpins/releases the lock around domain scanning, updates blocked averages as part of the measured cost, and walks domains with `SD_BALANCE_NEWIDLE` while `avg_idle` can afford the estimated max newidle cost. If it pulls work, notices locally queued CFS work, or detects higher-priority class changes, it returns a positive or negative result to restart scheduling appropriately; otherwise it may request NOHZ blocked-load work before the CPU enters idle.

Fair class callback flow:

- `task_tick_fair()` calls `entity_tick()` for each sched entity in the task's hierarchy. For non-queued tick contexts it then runs NUMA tick work, updates misfit/overutilized state, and applies core-scheduling tick logic.
- `prio_changed_fair()` ignores unqueued/no-op/single-CFS-task cases, then reschedules the current donor if its priority decreased or runs wakeup preemption for other queued tasks.
- `switched_to_fair()` attaches PELT state, refreshes max allowed capacity, and may reschedule/preempt if the task is queued.
- `switching_from_fair()` dequeues delayed entities before class switch, while `switched_from_fair()` detaches PELT state.
- `set_next_task_fair()` walks the entity hierarchy, sets each entity current on its `cfs_rq`, accounts runtime allocation, then starts hrtick, updates misfit state, and handles stop-tick logic for the selected task.

Fair group control flow allocates per-CPU `cfs_rq` and `sched_entity` objects for each task group, initializes bandwidth and runnable averages, attaches group entities when brought online, removes delayed/offline leaf state when unregistering, and propagates share/idle changes up the hierarchy under runqueue locks.

## State And Data Effects

The load balancer mutates both per-domain and per-runqueue state:

- `sd->balance_interval`, `sd->last_balance`, `sd->nr_balance_failed`, `sd->max_newidle_lb_cost`, `sd->last_decay_max_lb_cost`, `sd->newidle_*` fields.
- `sd->groups->sgc->capacity`, `min_capacity`, `max_capacity`, `next_update`, and affinity `imbalance`.
- root-domain overloaded/overutilized flags through `set_rd_overloaded()` and `set_rd_overutilized()`.
- runqueue capacity fields such as `rq->cpu_capacity`, `rq->next_balance`, `rq->max_idle_balance_cost`, `rq->idle_stamp`, `rq->idle_balance`, `rq->active_balance`, and `rq->push_cpu`.
- task placement state via `deactivate_task()`, `set_task_cpu()`, `attach_task()`, `attach_one_task()`, and task migration statistics.
- `p->sched_task_hot`, which is used to tag forced cache-hot migrations for accounting.

Blocked-load updates mutate PELT averages for CFS and other classes, leaf `cfs_rq` list membership, group load averages, `rq->has_blocked_load`, and `rq->last_blocked_load_update_tick`. When decay occurs, `cpufreq_update_util()` is called to notify frequency selection code.

NOHZ state includes `nohz.idle_cpus_mask`, per-CPU `rq->nohz_tick_stopped`, `nohz.has_blocked_load`, `nohz.needs_update`, `nohz.next_balance`, `nohz.next_blocked`, per-CPU atomic `nohz_flags`, and LLC shared `nr_busy_cpus`/`sd->nohz_idle`.

Core scheduling state in this chunk uses `rq->core->core_forceidle_count`, `core_forceidle_seq`, and each `cfs_rq`'s `forceidle_seq` and `zero_vruntime_fi` to normalize vruntime across forced-idle siblings.

Group scheduling mutates task-group and entity hierarchy state:

- `tg->cfs_rq[]`, `tg->se[]`, `tg->shares`, and `tg->idle`.
- `cfs_rq->tg`, `cfs_rq->rq`, `cfs_rq->idle`, `cfs_rq->h_nr_idle`, `cfs_rq->h_load`, `last_h_load_update`, and leaf-list state.
- group entity fields such as `se->cfs_rq`, `se->my_q`, `se->depth`, `se->parent`, `se->load`, and `se->avg.last_update_time`.

`DEFINE_SCHED_CLASS(fair)` publishes a static method table consumed by core scheduler code. `init_sched_fair_class()` allocates per-CPU masks used by balancing and opens `SCHED_SOFTIRQ`, so failed allocations or missing initialization would affect later balancing paths.

## Dependencies

Earlier portions of `fair.c` provide the core CFS and PELT primitives used throughout this chunk: `entity_eligible()`, `task_cfs_rq()`, `cfs_rq_of()`, `entity_tick()`, `set_next_entity()`, `enqueue_task_fair()`, `dequeue_task_fair()`, `pick_next_task_fair()`, `wakeup_preempt_fair()`, `cpu_load()`, `cpu_runnable()`, `task_util_est()`, `task_fits_cpu()`, `update_misfit_status()`, `update_load_avg()`, `attach_entity_load_avg()`, `detach_entity_load_avg()`, bandwidth throttling helpers, hrtick helpers, and NUMA helpers.

Core scheduler and topology dependencies include `struct rq`, `struct sched_domain`, `struct sched_group`, `struct root_domain`, `sched_domain_span()`, `sched_group_span()`, `group_balance_mask()`, `group_balance_cpu()`, `for_each_domain()`, `cpu_rq()`, CPU masks, RCU, runqueue locks, `stop_one_cpu_nowait()`, softirq APIs, and CPU hotplug/active masks.

Architecture and capacity dependencies include `arch_scale_cpu_capacity()`, `capacity_of()`, `scale_irq_capacity()`, `sched_asym_prefer()`, asymmetric packing/capacity domain pointers, SMT masks and helpers, `sched_smt_active()`, and energy-aware scheduling state through `sched_energy_enabled()` and root-domain performance domains.

Conditional dependencies:

- `CONFIG_NUMA_BALANCING`: task and group NUMA fault data, preferred nodes, `node_distance()`, `task_weight()`, `group_weight()`, `adjust_numa_imbalance()`, and NUMA stats printing.
- `CONFIG_FAIR_GROUP_SCHED`: task groups, hierarchical CFS runqueues, leaf CFS lists, group shares, and CFS bandwidth hierarchy.
- `CONFIG_NO_HZ_COMMON`: global `nohz` state, NOHZ flags, idle CPU mask, and nohz cross-call handling.
- `CONFIG_CFS_BANDWIDTH`: runtime initialization, throttle synchronization, unthrottle work, and offline unthrottle helpers.
- `CONFIG_SCHED_CORE`: core-cookie matching, forced-idle vruntime normalization, and fair-class throttled-task callback.
- `CONFIG_SCHED_SMT`, `CONFIG_PREEMPTION`, `CONFIG_UCLAMP_TASK`, `CONFIG_NUMA`, and `CONFIG_NO_HZ_FULL` alter branch availability or callback table fields.

External consumers include the generic scheduler class dispatcher, CPU hotplug paths, cgroup scheduler control, proc/debug sched stats, cpufreq/utilization update code, NOHZ tick logic, and NUMA balancing code.

## Risks And Invariants

- `enum group_type` order is semantic. `update_sd_pick_busiest()` and `update_pick_idlest()` compare enum values directly, so reordering changes load-balance policy.
- `can_migrate_task()` must run with the source runqueue lock held. It reads and mutates task scheduling state, affinity flags, and `env` fields that drive later pinned-task retries.
- `detach_task()` assumes the task is not current and not the current donor. Violating that invariant triggers warnings and would corrupt running-task state.
- Detached tasks are protected by the migrating state between source unlock and destination attach. `attach_tasks()` must eventually attach every task placed on `env->tasks`.
- `detach_tasks()` relies on `env->imbalance` monotonically decreasing for moved tasks. The `max_t(..., 1)` guard around `task_h_load()` prevents zero-load group accounting from causing loop exhaustion without progress.
- Load-balance loops are bounded by `env->loop_max` and `SCHED_NR_MIGRATE_BREAK`. Removing those bounds risks long IRQ-off sections or softirq latency.
- Pinned-task handling deliberately changes `env->dst_cpu` during a balance pass. Later code must not assume the original `this_cpu` remains the actual destination after `LBF_DST_PINNED` handling.
- `sd_parent->groups->sgc->imbalance` is a coarse affinity-imbalance signal. The comments acknowledge subtle/fragile behavior when later passes do not rediscover the same imbalance.
- `SD_SERIALIZE` only serializes selected large-domain balance passes. Skipped attempts are not retried immediately.
- Active balancing pushes a running task through CPU stopper context. It must verify CPU activity, stopper CPU identity, affinity to `push_cpu`, and `active_balance` ownership before detaching.
- NOHZ state uses atomic flags, memory barriers, and mask ordering to avoid losing blocked-load updates when CPUs enter or leave tick-stopped idle. Reordering mask and flag stores could miss idle CPUs or clear pending work.
- `sched_balance_newidle()` releases the runqueue lock while schedule is trying to pick idle. It compensates by marking `rq_modified_begin()`/`rq_modified_above()` and by treating newly queued CFS work as a pulled task.
- Capacity and overutilized flags influence both balancing and energy-aware scheduling. Incorrect `group_overutilized` or root-domain overutilized state can suppress or trigger balance decisions incorrectly.
- Core scheduling vruntime comparison assumes same core and relies on forced-idle sequence updates. The in-code comment flags unresolved generality beyond SMT2 and cgroup complexity.
- `alloc_fair_sched_group()` returns `0` on failure without freeing all earlier per-CPU allocations in this visible code path; cleanup may be handled by caller or adjacent code, but from this chunk alone partial-allocation cleanup is a risk to verify.
- `sched_group_set_idle()` updates `tg->idle` before walking CPUs. If a warning path trips because idle state did not change as expected, the code skips only that CPU's hierarchy update and still proceeds to share changes.
- `init_sched_fair_class()` does not check the return value of `zalloc_cpumask_var_node()`/`zalloc_cpumask_var()` in this chunk. The scheduler likely assumes early boot allocation success, but allocation failure behavior is not visible here.

## Unresolved Cross-Chunk References

- The opening of the load-balancer design comment is before line 9421, so the full mathematical setup for equations referenced at the start of this chunk is split across chunks.
- Most CFS entity mechanics are defined earlier: virtual runtime math, EEVDF eligibility, rb-tree timeline handling, enqueue/dequeue paths, PELT average primitives, task util estimation, bandwidth throttling, and NUMA placement.
- `sched_balance_find_dst_group()` is implemented in this chunk but the wakeup placement call chain that uses it is earlier, near `select_task_rq_fair()` and idle-sibling selection.
- `DEFINE_SCHED_CLASS(fair)` references many methods defined before this chunk, including enqueue/dequeue/yield/pick/select/migrate/dead/cpus-allowed/reweight/update-current callbacks.
- `active_load_balance_cpu_stop()` is scheduled here, but stopper infrastructure and `rq->active_balance_work` setup live in core scheduler code or struct initialization outside this chunk.
- The `nohz` structure definition begins before this chunk; only the later users and initialization are visible here.
- `struct rq`, `struct cfs_rq`, `struct sched_entity`, `struct task_group`, `struct sched_domain`, and `struct sched_group_capacity` field definitions are outside this file or outside this chunk.
- The exact semantics of `task_is_blocked()`, proxy execution donor state, core-cookie matching, and delayed dequeue are defined elsewhere; this chunk only applies those predicates.
- Cgroup scheduler file interfaces that call `sched_group_set_shares()` and `sched_group_set_idle()` are outside this chunk.
- Debug output helpers `print_cfs_rq()`, `print_numa_stats()`, and proc/seq-file call paths are outside this chunk.
