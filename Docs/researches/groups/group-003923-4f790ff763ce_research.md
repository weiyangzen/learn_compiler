## `sources/bpf-next/kernel/notifier.c`
- Purpose: core implementation of Linux notifier chains, with common list manipulation plus typed frontends for atomic, blocking, raw, and SRCU notifier heads.
- Important symbols: `notifier_chain_register()`, `notifier_chain_unregister()`, `notifier_call_chain()`, `notifier_call_chain_robust()`, exported `*_notifier_chain_*` APIs, and the built-in `die_chain` used by `notify_die()`.
- Configuration and instrumentation: `CONFIG_DEBUG_NOTIFIERS` validates callback text addresses; `CREATE_TRACE_POINTS` plus `trace_notifier_*` hooks record register/unregister/run events; `NOKPROBE_SYMBOL` blocks kprobe recursion on call sites.
- Dependencies: RCU primitives guard lockless readers; each chain type layers its own synchronization (`spin_lock_irqsave`, `rwsem`, caller-managed raw locking, `mutex` + SRCU).
- Integration role: this is shared kernel infrastructure for subsystem event fanout, including crash/debug paths via `register_die_notifier()`.
- Risks and study notes: registration is priority-ordered and may reject duplicate callbacks or duplicate priorities; robust rollback requires the chain to stay unchanged between forward and rollback passes, so RCU-managed mutation is explicitly unsafe there.

## `sources/bpf-next/kernel/nscommon.c`
- Purpose: shared initialization, teardown, ownership, and active-reference mechanics for `struct ns_common` namespace objects.
- Important symbols: `__ns_common_init()`, `__ns_common_free()`, `ns_owner()`, `__ns_ref_active_put()`, `__ns_ref_active_get()`, `may_see_all_namespaces()`.
- Configuration: `CONFIG_DEBUG_VFS` enables `ns_debug()` to assert that `ns_type` matches the supplied `proc_ns_operations`.
- Dependencies: proc namespace inode allocation (`proc_alloc_inum()`/`proc_free_inum()`), namespace tree helpers, user namespace ownership callbacks, and atomic/refcount helpers.
- Integration role: every namespace type that embeds `ns_common` can reuse this bootstrap and participate in the owner/active namespace tree model.
- Risks and study notes: active references cascade through owning user namespaces; the comments document resurrection and teardown invariants, so bugs here would affect liveness and visibility across namespace hierarchies. Initial namespaces are special-cased as always active.

## `sources/bpf-next/kernel/nsproxy.c`
- Purpose: manages `struct nsproxy`, the per-task bundle of namespace pointers, including clone/unshare/setns/exec transitions.
- Important symbols: `init_nsproxy`, `create_new_namespaces()`, `copy_namespaces()`, `unshare_nsproxy_namespaces()`, `switch_task_namespaces()`, `exec_task_namespaces()`, `SYSCALL_DEFINE2(setns, ...)`.
- Dependencies: per-namespace copy/get/put helpers (`copy_mnt_ns`, `copy_pid_ns`, `copy_net_ns`, etc.), credential APIs, `ns_common` install hooks via `validate_ns()`, ptrace permission checks, perf namespace notification.
- Integration role: central task-namespace switchboard. `prepare_nsset()`/`validate_nsset()` stage a future namespace set; `commit_nsset()` is the point-of-no-return that swaps creds, FS roots, IPC semaphores, time namespace state, and `nsproxy`.
- Configuration and behavior: `check_setns_flags()` rejects unsupported `CLONE_NEW*` bits when corresponding namespace configs are absent; `UNSHARE_EMPTY_MNTNS` is translated to 64-bit `CLONE_EMPTY_MNTNS`.
- Risks and study notes: error unwinding is long and ordered; reference/active-namespace accounting must stay balanced. `setns()` validates all requested namespaces before committing, which avoids partial task mutation.

## `sources/bpf-next/kernel/nstree.c`
- Purpose: global namespace indexing layer providing per-type trees, a unified tree, owner-scoped trees, ordered list traversal, and the `listns` syscall.
- Important symbols: `ns_tree_node_add/del`, `__ns_tree_add_raw()`, `__ns_tree_remove()`, `ns_tree_lookup_rcu()`, `__ns_tree_adjoined_rcu()`, `__ns_tree_gen_id()`, `SYSCALL_DEFINE4(listns, ...)`.
- Data structures and locking: each root keeps both an rbtree and an order-mirrored list; `ns_tree_lock` is a seqlock for writers and retrying RCU readers, with guard macros for writer and exclusive-reader sections.
- Dependencies: `proc_ns_operations` ownership callbacks, `ns_get_unless_inactive()`, user-copy helpers, current namespace visibility helpers, and namespace type constants.
- Integration role: supports lookup by globally unique namespace ID, owner-based enumeration, and paginated listing from either the unified namespace space or a single type.
- Risks and study notes: list iteration drops and reacquires RCU around `put_user()`, so it pins returned namespaces via temporary refs (`legitimize_ns()`). The API assumes `ns_id` uniqueness across all namespace types.

## `sources/bpf-next/kernel/padata.c`
- Purpose: generic framework for parallel processing with ordered serialization, plus an init-time multithreaded helper and sysfs-configurable CPU masks.
- Important symbols: `padata_do_parallel()`, `padata_do_serial()`, `padata_do_multithreaded()`, `padata_alloc()/free()`, `padata_alloc_shell()/free_shell()`, `padata_set_cpumask()`.
- Core mechanics: `parallel_data` tracks sequence numbers, per-CPU reorder queues, and serialization queues; parallel callbacks may run out of a bounded global `padata_work` pool, then feed ordered completion through `padata_reorder()`.
- Dependencies: workqueues, RCU, cpumasks, CPU hotplug callbacks, sysfs `kobject` plumbing, and per-CPU allocations.
- Configuration and integration: hotplug support rebuilds internal CPU mappings; sysfs exposes `serial_cpumask` and `parallel_cpumask`; init allocates one `padata_work` per possible CPU.
- Risks and study notes: correctness depends on every parallelized item eventually calling `padata_do_serial()`. Reordering logic handles sequence wraparound and same-CPU completion races. When work items are exhausted, parallel work falls back to the caller context.

## `sources/bpf-next/kernel/panic.c`
- Purpose: kernel panic, oops, warning, taint, and panic-policy implementation, including crash dump ordering and panic-time CPU coordination.
- Important symbols: `vpanic()`, `panic()`, `panic_try_start()`, `panic_in_progress()`, `nmi_panic()`, `check_panic_on_warn()`, `add_taint()`, `print_tainted[_verbose]()`, `panic_notifier_list`.
- Configuration and interfaces: sysctls for `panic`, `panic_on_oops`, `panic_print`/`panic_sys_info`, `panic_on_warn`, `warn_limit`, plus sysfs `warn_count`; boot params include `panic_force_cpu`, `oops=panic`, `panic_on_taint`, `panic_sys_info=...`.
- Dependencies: kmsg dump, kgdb, kexec/crash dump, console flush/replay, notifier chains, sysctl/sysfs, debugfs `clear_warn_once`, backtrace helpers, arch overrides for stop/shutdown behavior.
- Integration role: this is the top-level fatal error path, ordering console escalation, stack dump, CPU shutdown, notifier execution, sys-info dumping, optional crash kernel handoff, and timed reboot.
- Risks and study notes: panic redirection to a forced CPU is crash-dump specific and guarded by `panic_redirect_cpu`; repeated WARN in panic path is explicitly defused. The file also owns taint semantics, so policy changes here affect lockdown and admin observability.

## `sources/bpf-next/kernel/params.c`
- Purpose: parses kernel/module parameters, provides standard type handlers, manages dynamic string storage, and exports sysfs attributes for parameters.
- Important symbols: `parse_args()`, `parse_one()`, `param_set_*` / `param_get_*` helpers, `param_array_ops`, `param_ops_charp/bool/...`, `kernel_param_lock/unlock()`, `module_param_sysfs_setup()`.
- Configuration: `CONFIG_SYSFS` enables locking and sysfs exposure; `CONFIG_MODULES` switches between built-in/global mutex usage and per-module mutexes.
- Dependencies: kernel parameter tables, security lockdown (`KERNEL_PARAM_FL_HWPARAM`), tainting for unsafe params, kobject/sysfs module infrastructure, dynamic allocation tracking via `kmalloced_params`.
- Integration role: common substrate for boot command line parsing and runtime `/sys/module/.../parameters/*` access, including built-in pseudo-modules under `/sys/module`.
- Risks and study notes: `param_array()` mutates the input buffer in place; `charp` parameters use tracked allocations so replacement strings can be freed later. Unsafe parameters can taint the kernel or be blocked by lockdown.

## `sources/bpf-next/kernel/pid.c`
- Purpose: PID object lifetime, ID allocation, task/PID association, pidfd helpers, and pid-namespace sysctl registration.
- Important symbols: `alloc_pid()`, `free_pid()`, `put_pid()`, `find_pid_ns()`, `pid_task()`, `get_task_pid()`, `pidfd_get_task()`, `SYSCALL_DEFINE2(pidfd_open, ...)`, `SYSCALL_DEFINE3(pidfd_getfd, ...)`.
- Core mechanics: PID numbers are allocated from namespace-local IDRs under `pidmap_lock`; a single `struct pid` stores one `upid` per namespace level and hashed task lists per `PIDTYPE_*`.
- Dependencies: pidfs hooks, namespace active-reference accounting (`ns_ref_active_get/put`), tasklist lock + RCU for attachment/lookup, sysctl tables rooted in the active PID namespace.
- Integration role: connects process identity, namespace-local numbering, proc/sysctl visibility, and pidfd-based task/file-descriptor operations.
- Risks and study notes: `alloc_pid()` does multilevel allocation and has nuanced retry behavior for `idr_preload()` under lock. PID visibility is delayed until `idr_replace()` publishes the fully initialized object. `free_pid()` wakes the namespace reaper as counts shrink.

## `sources/bpf-next/kernel/pid_namespace.c`
- Purpose: PID namespace creation, destruction, reaping, reboot behavior, and `/proc/.../ns/pid*` operations.
- Important symbols: `create_pid_namespace()`, `copy_pid_ns()`, `put_pid_ns()`, `zap_pid_ns_processes()`, `reboot_pid_ns()`, `pidns_operations`, `pidns_for_children_operations`.
- Dependencies: `ns_common` init/free, namespace tree registration, PID sysctl registration, user-namespace ownership and ucounts, task signaling/waiting, workqueue-delayed destruction.
- Integration role: glues namespace lifecycle to process creation and exit. New namespaces get sysctls, namespace IDs, owner tracking, and a cache sized for their nesting level.
- Security and policy: `pidns_install()` requires `CAP_SYS_ADMIN` in both the target namespace owner and the installing creds, and only allows entering the current PID namespace or a descendant.
- Risks and study notes: teardown is deferred and can cascade up parent PID namespaces when refs hit zero. `zap_pid_ns_processes()` relies on killing remaining tasks, ignoring `SIGCHLD`, and waiting until only the reaper remains.

## `sources/bpf-next/kernel/pid_sysctl.h`
- Purpose: optional per-PID-namespace sysctl support for `vm.memfd_noexec`.
- Important symbols: `pid_mfd_noexec_dointvec_minmax()`, `pid_ns_ctl_table_vm[]`, `register_pid_ns_sysctl_table_vm()`.
- Configuration: only active when both `CONFIG_SYSCTL` and `CONFIG_MEMFD_CREATE` are enabled; otherwise registration is a no-op stub.
- Dependencies: active PID namespace lookup, namespace capability checks, inherited parent enforcement via `pidns_memfd_noexec_scope()`, standard `proc_dointvec_minmax`.
- Integration role: extends pid-namespace policy into the `vm` sysctl hierarchy while enforcing that children cannot set a weaker value than their parent.
- Risks and study notes: the handler computes an effective floor from the parent before writes, so reads/writes observe inheritance constraints rather than raw local state.

## `sources/bpf-next/kernel/power/Kconfig`
- Purpose: power-management feature matrix for suspend, hibernation, autosleep, wakelocks, debug options, workqueue power efficiency, and energy model.
- Important symbols/config: `SUSPEND`, `HIBERNATION`, `PM_SLEEP`, `PM_AUTOSLEEP`, `PM_WAKELOCKS`, `DPM_WATCHDOG`, `WQ_POWER_EFFICIENT_DEFAULT`, `ENERGY_MODEL`.
- Dependency structure: major power features depend on architecture capability symbols like `ARCH_SUSPEND_POSSIBLE` / `ARCH_HIBERNATION_POSSIBLE`, and select supporting crypto, CRC, PM core, or CPU hotplug pieces as needed.
- Integration role: drives which source files in `kernel/power/` build and which runtime interfaces exist, including sysfs files mentioned in help text.
- Risks and study notes: several options materially change behavior rather than just exposing features, especially `SUSPEND_SKIP_SYNC`, `PM_USERSPACE_AUTOSLEEP`, watchdog panic timeouts, and default workqueue power-efficiency mode.

## `sources/bpf-next/kernel/power/Makefile`
- Purpose: build rules for `kernel/power`.
- Important configuration: `CONFIG_DYNAMIC_DEBUG` adds `-DDEBUG` to `swap.o`, `snapshot.o`, and `energy_model.o`; `KASAN_SANITIZE_snapshot.o := n` disables KASAN for snapshot code.
- Object selection: core PM pieces are added conditionally (`main.o`, `suspend.o`, `hibernate.o`, `autosleep.o`, `wakelock.o`, etc.) based on Kconfig symbols.
- Energy model integration: `CONFIG_ENERGY_MODEL` builds `em.o` from `energy_model.o`, and `CONFIG_NET` further appends `em_netlink_autogen.o` and `em_netlink.o`.
- Study notes: this file is the authoritative source for whether the new energy-model netlink path is compiled; no code inference is needed beyond these object lists.

## `sources/bpf-next/kernel/power/autosleep.c`
- Purpose: opportunistic suspend/hibernate loop driven by wakeup counts and a dedicated ordered workqueue.
- Important symbols: `autosleep_state`, `try_to_suspend()`, `queue_up_suspend_work()`, `pm_autosleep_set_state()`, `pm_autosleep_lock()/unlock()`, `pm_autosleep_init()`.
- Dependencies: wakeup-source accounting (`pm_get_wakeup_count`, `pm_save_wakeup_count`), suspend/hibernate entrypoints, and PM wakeup autosleep toggling.
- Integration role: when enabled, it requeues itself after each attempt and uses a dedicated wakeup source to guard state transitions.
- Risks and study notes: the file documents a lock-order hazard around `autosleep_lock`; callers without an active wakeup source must use `mutex_lock_interruptible()` semantics via `pm_autosleep_lock()`. Unknown wakeups trigger a half-second backoff to avoid suspend/wakeup thrashing.

## `sources/bpf-next/kernel/power/console.c`
- Purpose: suspend/resume console VT switching support, with per-device registration of whether a switch is required.
- Important symbols: `pm_vt_switch_required()`, `pm_vt_switch_unregister()`, `pm_prepare_console()`, `pm_restore_console()`, internal `pm_vt_switch()` policy helper.
- Dependencies: VT/console APIs (`vt_move_to_console`, `vt_kmsg_redirect`), device tracking list, and `console_suspend_enabled`.
- Integration role: lets graphics/console-related drivers opt into switchless suspend/resume when safe, reducing flicker and latency.
- Risks and study notes: default behavior is conservative. If no driver has registered, or console suspend is disabled, VT switching still happens. State is global and mutex-protected, with `vt_switch_done` preventing mismatched restore logic.

## `sources/bpf-next/kernel/power/em_netlink.c`
- Purpose: generic-netlink control and event path for energy-model performance domains and performance tables.
- Important symbols: `dev_energymodel_nl_get_perf_domains_doit/dumpit()`, `dev_energymodel_nl_get_perf_table_doit()`, `em_notify_pd_created/updated/deleted()`, `em_netlink_init()`.
- Dependencies: generic netlink family definitions from the autogenerated header, `em_perf_domain_get_by_id()`, `for_each_em_perf_domain()`, RCU access to perf-state tables, and `uapi/linux/dev_energymodel.h`.
- Integration role: exposes EM metadata to userspace and multicasts create/update/delete events to listeners in `DEV_ENERGYMODEL_NLGRP_EVENT`.
- Risks and study notes: message-size calculation is explicit and easy to get wrong if attributes evolve. Dump iteration uses `cb->args[0]` as a start index but this code does not update it, so resumption behavior depends on surrounding generic-netlink machinery or may be incomplete.

## `sources/bpf-next/kernel/power/em_netlink.h`
- Purpose: small abstraction layer for EM netlink helpers, with stubs when EM or networking is disabled.
- Important symbols: `for_each_em_perf_domain()`, `em_perf_domain_get_by_id()`, `em_notify_pd_created/deleted/updated()`.
- Configuration: real declarations exist only under `CONFIG_ENERGY_MODEL && CONFIG_NET`; otherwise inline stubs return `-EINVAL`/`NULL` or no-op.
- Integration role: keeps `energy_model.c` and other users buildable without scattering config ifdefs.
- Study notes: the stubs intentionally degrade functionality rather than emulate it, so callers must tolerate disabled netlink support.

## `sources/bpf-next/kernel/power/em_netlink_autogen.c`
- Purpose: auto-generated generic-netlink family registration for the device energy model API.
- Important symbols: per-command `nla_policy` arrays, `dev_energymodel_nl_ops[]`, multicast group table, and `dev_energymodel_nl_family`.
- Configuration and generation: generated from `Documentation/netlink/specs/dev-energymodel.yaml` by `tools/net/ynl/ynl-regen.sh`; family is `netnsok` and uses `parallel_ops`.
- Integration role: wires command numbers to the manual handlers in `em_netlink.c`, including `GET_PERF_DOMAINS` do/dump and `GET_PERF_TABLE` do.
- Risks and study notes: because it is generated, local manual edits are not durable; API changes should happen in the YAML spec and regeneration pipeline.

## `sources/bpf-next/kernel/power/em_netlink_autogen.h`
- Purpose: generated declarations for the energy-model generic-netlink family.
- Important symbols: handler prototypes, `DEV_ENERGYMODEL_NLGRP_EVENT`, and extern `dev_energymodel_nl_family`.
- Dependencies: includes netlink/genetlink headers plus the UAPI family definitions.
- Integration role: shared contract between generated family registration and handwritten netlink implementation.
- Study notes: like the `.c` peer, this should be treated as generated ABI glue rather than handwritten kernel logic.

## `sources/bpf-next/kernel/power/energy_model.c`
- Purpose: energy-model registration, update, debugfs exposure, CPU-capacity adjustment, and netlink-visible performance-domain management.
- Important symbols: `em_dev_register_perf_domain()`, `em_dev_register_pd_no_update()`, `em_dev_unregister_perf_domain()`, `em_dev_update_perf_domain()`, `em_dev_update_chip_binning()`, `em_update_performance_limits()`, `for_each_em_perf_domain()`, `em_perf_domain_get_by_id()`.
- Data model: each `em_perf_domain` has an ID, optional CPU mask, flags, min/max allowed perf-state indexes, and an RCU-protected `em_perf_table` with kref-based lifetime.
- Dependencies: CPUFreq, OPP power calculation, scheduler energy rebuild, debugfs, IDA/list management, mutexes, RCU, and the optional EM netlink layer for notifications and lookup.
- Integration role: central EM registry for both scheduler/power decisions and userspace introspection. CPU domains get extra handling for capacity normalization and inefficient-frequency propagation into CPUFreq policy state.
- Risks and study notes: lock ordering matters: comments explicitly forbid taking `em_pd_mutex` while holding `em_pd_list_mutex`. Runtime table updates are RCU-swapped and refcounted, so stale readers remain valid. Non-CPU devices can unregister; CPU-device EMs are intentionally not unregistered here.
