# Chunk Research: chunk_e56f33b78975_0001

Source path: `sources/linux/kernel/sched/ext.c`  
Line range: 1-8986

## Scope And Role

This chunk contains almost all of Linux's sched_ext core implementation: global scheduler-instance state, task and dispatch-queue lifecycle management, the `ext_sched_class` hooks, cgroup and sub-scheduler support, enable/disable/error handling, sysfs/debug/lockup integration, BPF `struct_ops` registration, system integration, and the first large portion of BPF kfunc helpers. The file continues past this chunk, and the last visible section ends at the start of the `bpf_iter_scx_dsq_new` documentation.

## APIs And Entry Points

- Scheduler-class integration is exported through `DEFINE_SCHED_CLASS(ext)`, wiring enqueue/dequeue/yield/pick/put/set-next/select-rq/task-tick/hotplug/reweight/current-update hooks to sched_ext implementations.
- Core exported scheduler helpers include `ext_server_init()`, `scx_prio_less()` under `CONFIG_SCHED_CORE`, `task_should_scx()`, `scx_allow_ttwu_queue()`, `scx_rcu_cpu_stall()`, `scx_softlockup()`, `scx_hardlockup()`, `print_scx_info()`, and `init_sched_ext_class()`.
- Task lifecycle APIs used by scheduler core include `init_scx_entity()`, `scx_pre_fork()`, `scx_fork()`, `scx_post_fork()`, `scx_cancel_fork()`, `sched_ext_dead()`, and `scx_check_setscheduler()`.
- Cgroup/group-scheduling hooks, when configured, include `scx_tg_init()`, `scx_tg_online()`, `scx_tg_offline()`, `scx_cgroup_can_attach()`, `scx_cgroup_move_task()`, `scx_cgroup_cancel_attach()`, `scx_group_set_weight()`, `scx_group_set_idle()`, and `scx_group_set_bandwidth()`.
- Sysfs exposes global sched_ext state through `/sys/kernel/sched_ext` attributes `state`, `switch_all`, `nr_rejected`, `hotplug_seq`, and `enable_seq`; per-scheduler kobjects expose `ops` and `events`.
- BPF `struct sched_ext_ops` is registered via `bpf_sched_ext_ops`; registration calls `scx_enable()`, unregistration calls `scx_disable()` and flushes disable work, update is rejected with `-EOPNOTSUPP`.
- Visible BPF kfuncs include DSQ insertion and movement helpers: `scx_bpf_dsq_insert___v2()`, compatibility `scx_bpf_dsq_insert()`, `__scx_bpf_dsq_insert_vtime()`, compatibility `scx_bpf_dsq_insert_vtime()`, `scx_bpf_dispatch_nr_slots()`, `scx_bpf_dispatch_cancel()`, `scx_bpf_dsq_move_to_local___v2()`, compatibility `scx_bpf_dsq_move_to_local()`, `scx_bpf_dsq_move_set_slice()`, `scx_bpf_dsq_move_set_vtime()`, `scx_bpf_dsq_move()`, `scx_bpf_dsq_move_vtime()`, `scx_bpf_reenqueue_local()`, `scx_bpf_create_dsq()`, `scx_bpf_task_set_slice()`, `scx_bpf_task_set_dsq_vtime()`, `scx_bpf_kick_cpu()`, `scx_bpf_dsq_nr_queued()`, and `scx_bpf_destroy_dsq()`.
- Under `CONFIG_EXT_SUB_SCHED`, visible sub-scheduler APIs include `scx_bpf_sub_dispatch()`, child scheduler lookup/linkage, cgroup lifetime notifier registration, and parent attach/detach flows.

## Main State

- `scx_root` is the transitional global root scheduler pointer. Comments explicitly warn that naked dereferences are temporary while multi-scheduler support is being introduced.
- `scx_sched_all` and, under sub-scheduler support, `scx_sched_hash`, track active scheduler instances under `scx_sched_lock` plus `scx_enable_mutex` or RCU read-side protection.
- `scx_tasks` is a dedicated all-task list protected by `scx_tasks_lock`, used because disabling must safely walk tasks even after normal PID visibility is gone.
- Enable/disable state is modeled by `scx_enable_state_var` plus static keys `__scx_enabled` and `__scx_switched_all`; `scx_switching_all`, `scx_init_task_enabled`, `scx_nr_rejected`, `scx_hotplug_seq`, and `scx_enable_seq` expose global lifecycle progress.
- Each `struct scx_sched` owns per-node global DSQs, per-CPU scheduler state, per-CPU bypass DSQs, a user DSQ rhashtable, a helper kthread, watchdog timeout, exit info, bypass state, and optional sub-scheduler/cgroup metadata.
- Each task's `p->scx` fields carry state (`SCX_TASK_*`), DSQ membership, runnable-list membership, `ops_state` queueing/queued/dispatching state plus qseq, slice, DSQ vtime, weight, scheduler pointer, direct-dispatch state, migration holding/sticky CPU markers, and cgroup-move bookkeeping.
- Each rq's `rq->scx` state includes local DSQ, runnable list, deferred direct-dispatch locals, deferred reenqueue lists, kick cpumasks, `kick_sync`, balance flags, `nr_running`, `nr_immed`, `extra_enq_flags`, CPU online/release state, and dispatch helper state.

## Control Flow

### Enabling Root Sched

`scx_enable()` creates a singleton RT helper worker and runs either root or sub-scheduler enable work. Root enable (`scx_root_enable_workfn()`) serializes with `scx_enable_mutex`, allocates kick-sync arrays and a scheduler instance, publishes `scx_root` under CPU hotplug read lock, links the scheduler, calls optional `ops.init()`, validates hotplug sequence and ops flags, enters bypass mode, initializes cgroups and every task under `scx_fork_rwsem`, enables the static key, switches eligible tasks to `ext_sched_class`, leaves bypass mode, transitions to `SCX_ENABLED`, emits a kobject uevent, and increments `scx_enable_seq`. Failures after arming the scheduler route through `scx_error()` and the normal disable path so userspace receives structured exit info.

### Enabling Sub-Scheds

Sub-scheduler enable finds a parent scheduler for `ops->sub_cgroup_id`, allocates and links a child scheduler, calls child `ops.init()`, asks parent `ops.sub_attach()`, enters child bypass, maps the cgroup subtree to the child scheduler, initializes tasks for the child while they still belong to the parent, then atomically disables/exits them from the parent and enables them on the child. `SCX_TASK_SUB_INIT` and `scx_enabling_sub_sched` handle races with task exit between child init and enable.

### Disabling And Exit

`scx_error()`, sysrq reset, BPF unregister, lockup handlers, cgroup-offline notifications, and parent-exit propagation converge on `scx_disable()`. `scx_claim_exit()` atomically claims `exit_kind`, sets `aborting`, propagates parent exits to descendants, and queues irq work. The irq work optionally dumps state and queues scheduler helper work. Root disable enters bypass, waits for descendants, moves all tasks out of sched_ext, disables cgroup support, clears static keys, disables idle integration, calls `ops.exit()`, unlinks the scheduler, clears `scx_root`, deletes kobjects, frees kick syncs, and finally disables bypass. Sub-scheduler disable similarly bypasses its subtree, waits for descendants, moves tasks back to the parent scheduler, unlinks, emits parent `sub_detach`, calls child `ops.exit()`, and deletes kobjects.

### Enqueue, Dispatch, And Pick

`enqueue_task_scx()` marks a task runnable, updates rq counts, calls `ops.runnable()`, starts the deadline server if needed, and delegates to `do_enqueue_task()`. `do_enqueue_task()` selects among local, global, bypass, direct-dispatch, or BPF `ops.enqueue()` paths. If the BPF side accepts custody without immediate dispatch, the task transitions through `SCX_OPSS_QUEUEING` to `SCX_OPSS_QUEUED` and `SCX_TASK_IN_CUSTODY`.

`dispatch_enqueue()` is the central DSQ insert primitive. It supports local DSQs, per-node global DSQs, bypass DSQs, user DSQs, FIFO and vtime-priority ordering, `SCX_ENQ_HEAD`, `SCX_ENQ_PREEMPT`, `SCX_ENQ_IMMED`, DSQ sequence numbers for iterators, custody transitions, and release-store clearing of `ops_state`. Built-in DSQs reject vtime priority mode.

`balance_one()` tries to keep a runnable previous SCX task with remaining slice, consume local/global/bypass DSQs, call BPF `ops.dispatch()`, flush the per-CPU dispatch buffer, and protect against dispatch loops with `SCX_DSP_MAX_LOOPS`. `do_pick_task_scx()` runs balance with rq unpinned, queues deferred callbacks, handles higher-priority class interference, keeps previous task when requested, or pops the first local DSQ task.

### Dequeue, Reenqueue, And Migration

`dequeue_task_scx()` removes runnable state, resolves queueing/dispatching races via `ops_state`, calls `ops.stopping()`/`ops.quiescent()` when appropriate, adjusts rq counts, removes DSQ membership, and clears direct dispatch. `dispatch_dequeue()` handles tasks on DSQs, deferred direct-dispatch lists, and races with local-DSQ dispatch using `holding_cpu`.

Task movement among DSQs uses `task_can_run_on_remote_rq()`, `unlink_dsq_and_lock_src_rq()`, `move_remote_task_to_local_dsq()`, `move_local_task_to_local_dsq()`, and `move_task_between_dsqs()` to coordinate DSQ locks, rq locks, CPU affinity, migration-disabled tasks, offline rqs, and fallback to global DSQs.

Deferred work paths handle direct dispatch to remote local DSQs and reenqueue requests. `schedule_dsq_reenq()` queues local or user DSQ reenqueue work, `process_deferred_reenq_locals()` bounds repeated local reenqueues, `reenq_user()` cursor-walks user DSQs, and `run_deferred()` drains all pending deferred lists.

### Bypass Mode

Bypass mode is a forward-progress mechanism for disable, PM, and scheduler failures. `scx_bypass()` increments/decrements bypass depth, enables/disables bypass dispatch hosting, propagates bypass state to descendants, toggles per-CPU bypass flags, cycles runnable tasks through scheduler dequeue/enqueue to move them to bypass DSQs, and reschedules CPUs. Bypass suppresses BPF `select_cpu`, `enqueue`, `dispatch`, normal slice trust, kicks during PM, and custom core-sched ordering. A periodic bypass load-balancer redistributes overloaded per-CPU bypass DSQs across NUMA nodes.

### Watchdog, Lockups, And Debug

The watchdog uses a global delayed work with interval equal to half the shortest active scheduler timeout. It checks each rq runnable list for tasks that exceeded their scheduler's timeout and triggers `SCX_EXIT_ERROR_STALL`. The tick path detects watchdog work stalls. RCU stall, softlockup, and hardlockup hooks call `handle_lockup()` to disable sched_ext; hardlockup defers through irq work because `scx_sched_lock` is not NMI-safe.

Debug dumps collect scheduler exit context, optional BPF dump output, CPU state, task state, stack traces, and event counters into `scx_exit_info->dump` and tracepoints. SysRq-D walks all schedulers and calls the same dump path with `SCX_EXIT_NONE`.

## Dependencies

- Scheduler core dependencies: `struct rq`, `task_rq_lock()`, `rq_lock_irqsave()`, `sched_class` ordering, `activate_task()`, `deactivate_task()`, `set_task_cpu()`, `update_curr_common()`, `dl_server_*`, `rq_modified_*`, `wakeup_preempt()`, `resched_curr()`, `resched_cpu()`, `sched_update_tick_dependency()`, and core scheduling when `CONFIG_SCHED_CORE` is enabled.
- BPF dependencies: `bpf_struct_ops`, BTF verifier callbacks, BTF kfunc ID sets, `struct bpf_prog_aux`, `scx_prog_sched()`, verifier access control, and generated CFI stubs for `sched_ext_ops`.
- Concurrency primitives: raw rq spinlocks, raw spinlocks, mutexes, percpu rwsems, RCU, RCU work, irq work, delayed work, kthread workers, timers, atomics, static keys, memory barriers, acquire/release atomics, and lockdep assertions.
- Cgroup dependencies: task groups, cgroup task iteration, cgroup lifetime notifier, cgroup IDs, default hierarchy, and optional group scheduling/sub-scheduler configs.
- Data structures: rhashtable for sched and DSQ lookup, rbtrees for vtime priority DSQs, lists for DSQ/runnable/task iteration, llists for deferred DSQ frees, cpumasks for kicking and bypass balancing, seq_buf for dumps.
- External declarations and macros are heavily used from scheduler headers and sched_ext headers: `struct scx_sched`, `struct sched_ext_entity`, `struct scx_dispatch_q`, `SCX_*` constants, `scx_task_sched()`, `scx_task_on_sched()`, `scx_bypassing()`, `scx_enabled()`, `scx_idle_*`, and BPF-visible helper prototypes.

## Risks And Invariants

- The code has several explicit lock-order and race-sensitive protocols. `ops_state` transitions use acquire/release semantics to coordinate enqueue, dispatch, and dequeue. Violating these transitions can enqueue a task after dequeue or lose BPF custody notifications.
- `holding_cpu` and `sticky_cpu` are critical for distinguishing internal SCX migrations and DSQ-to-local transfers from concurrent dequeue. Incorrect clearing or reuse can corrupt task ownership or rq association.
- Direct dispatch relies on the per-CPU `direct_dispatch_task` marker and task-local `ddsp_dsq_id`/`ddsp_enq_flags`; stale state is explicitly cleared in multiple paths. Missing a clear can dispatch a later task using an old verdict.
- Bypass is designed for failure recovery and intentionally avoids mutexes/rwsems while the scheduler may be wedged. Any future bypass changes that introduce blocking locks risk deadlocking during disable or PM.
- `scx_root` usage is explicitly transitional for multi-scheduler support. Naked dereferences are safe only in narrow contexts and are called out as markers needing future per-scheduler association.
- DSQ destruction requires the DSQ to be empty, invalidates the ID, removes it from the rhashtable, and defers freeing through irq work plus RCU. Using a DSQ after invalidation or failing to quiesce deferred reenqueues risks UAF or dispatch to destroyed queues.
- BPF callbacks are verifier-constrained but still untrusted for return values, CPU IDs, flags, and errno. The chunk sanitizes CPU IDs, enqueue flags, dispatch batch overflow/underflow, invalid errno values, unsupported vtime on built-in DSQs, and illegal queue modes.
- Root enable is intentionally offloaded to an RT kthread because the enabling caller can become `SCHED_EXT` and starve under fair-class saturation. Changing this flow could reintroduce bootstrapping hangs.
- Sub-scheduler transitions are especially race-sensitive: cgroup subtree mapping, duplicate task iteration, exiting tasks, parent failure during child disable, and descendant disable waiting must stay consistent.
- Bypass load balancing and DSQ consumption loops include batching and abort checks to avoid live-lock under adversarial or broken BPF schedulers.

## Unresolved Cross-Chunk References

- The chunk ends immediately after the documentation header for `bpf_iter_scx_dsq_new`; the DSQ iterator creation/destruction/next kfunc implementation and any remaining kfunc sets are in the next chunk.
- `scx_kfunc_context_filter()` is referenced by visible kfunc ID sets but its definition is outside this line range.
- `__scx_bpf_select_cpu_and`, `scx_bpf_select_cpu_and`, and `scx_bpf_select_cpu_dfl` appear in the unlocked kfunc set, but their implementations are not visible in this chunk.
- `scx_read_events()` is forward-declared and used for sysfs and dumps here, but its visible definition lies after this chunk.
- String formatting helpers for BPF dump paths, including `__bstr_format()` and `bstr_format()`, are referenced by state structures and later kfuncs but are outside this chunk.
- File-level initialization after `init_sched_ext_class()`, including module init registration and later BTF kfunc group registration details, continues beyond this chunk.
