## `sources/bpf-next/kernel/trace/trace_syscalls.c`
- Purpose: implements ftrace/perf syscall entry/exit events, metadata lookup by syscall number, event field/print format generation, and optional faulting-in of user memory for selected syscall arguments.
- Important symbols: `syscalls_metadata`/`syscalls_metadata_sparse` map nr→`struct syscall_metadata`; `check_faultable_syscall()` annotates which syscall args are copied from userspace; `ftrace_syscall_enter()`/`ftrace_syscall_exit()` emit ring-buffer events; `perf_syscall_enter()`/`perf_syscall_exit()` do the perf/BPF path under `CONFIG_PERF_EVENTS`.
- Dependencies/config: relies on linker ranges `__start_syscalls_metadata`..`__stop_syscalls_metadata`, arch hooks like `arch_syscall_addr()` and compat filtering, `CONFIG_HAVE_SPARSE_SYSCALL_NR`, and trace/perf infrastructure. `TRACE_ITER(VERBOSE)` changes printing behavior; special handling exists for `__NR_openat`.
- Integration role: binds syscall metadata to trace event classes (`event_class_syscall_enter/exit`), registers/unregisters global syscall tracepoints on first/last consumer, and populates dynamic event payloads so tracefs/perf/BPF can consume consistent syscall records.
- Risks: user memory capture is bounded but still subtle; size/offset packing into 16-bit fields in `syscall_put_data()` is easy to misuse; sparse/non-sparse nr mapping must stay aligned with arch syscall tables; enable/disable refcounting and global `syscall_buffer` lifetime are concurrency-sensitive.
- Study notes: follow the flow `init_ftrace_syscalls()` → `init_syscall_trace()` → `reg_event_syscall_*()` → `ftrace/perf handlers`; the user-string path centers on `sys_fault_user()`, `syscall_get_data()`, and `syscall_put_data()`.

## `sources/bpf-next/kernel/trace/trace_uprobe.c`
- Purpose: dynamic tracing backend for uprobes/uretprobes, including tracefs command parsing, event registration, argument fetching from userspace state, trace printing, and perf/BPF integration.
- Important symbols: `struct trace_uprobe` combines dyn-event state, `uprobe_consumer`, backing file/path, offset, per-cpu hit counter, and `trace_probe`; `__trace_uprobe_create()` parses `p|r[:grp/event] path:offset[%return][(ref)] [FETCHARGS]`; `uprobe_dispatcher()`/`uretprobe_dispatcher()` drive runtime delivery.
- Dependencies/config: builds on `trace_probe`, dyn-events, uprobes, tracefs seq/file ops, and optionally `CONFIG_PERF_EVENTS`/`CONFIG_BPF_EVENTS`. Per-cpu scratch storage is managed by `uprobe_buffer_*()`. Fetching depends on arch register helpers and user memory accessors.
- Integration role: exposes `uprobe_events` and `uprobe_profile` tracefs files, turns command strings into trace event calls, and fan-outs a single probe hit to trace consumers, perf consumers, and BPF programs.
- Risks: command parsing is permissive but complex around `:` in paths, `%return`, and reference counters; per-cpu buffer sizing is capped at `PAGE_SIZE`, so large fetched payloads truncate; duplicate-event and ref-counter validation must prevent conflicting registrations.
- Study notes: the core runtime path is `uprobe_dispatcher()` → `prepare_uprobe_buffer()` → trace/perf emitters. For event lifecycle, study `alloc_trace_uprobe()`, `register_trace_uprobe()`, `probe_event_enable()/disable()`, and the tracefs create/delete path.

## `sources/bpf-next/kernel/trace/tracing_map.c`
- Purpose: lock-free fixed-capacity hash map specialized for tracing aggregations, with preallocated elements, atomic sum/var fields, and sorted snapshot export.
- Important symbols: `tracing_map_insert()` / `tracing_map_lookup()` share `__tracing_map_insert()`; `tracing_map_add_sum_field()`, `tracing_map_add_var()`, and `tracing_map_add_key_field()` define element layout; `tracing_map_sort_entries()` exports current entries sorted by key or sum.
- Dependencies/config: uses `jhash`, atomics, page-backed `tracing_map_array`, and optional client callbacks via `struct tracing_map_ops`. Capacity is bounded by `TRACING_MAP_BITS_{MIN,MAX}` and field counts from the header.
- Integration role: provides a no-allocation-in-hotpath aggregation primitive for tracers/histograms that need concurrent inserts and later ordered reporting.
- Risks: no deletion or resize, so exhaustion permanently turns inserts into drops until cleared; collisions are managed by linear probing and a duplicated table size, but pathological hash/key behavior can still hurt; correctness depends on memory ordering around publishing `entry->val`.
- Study notes: understand the two-level storage model: hash table entries (`struct tracing_map_entry`) point at a preallocated pool of `struct tracing_map_elt`. Sorting builds temporary `tracing_map_sort_entry` wrappers rather than traversing users directly.

## `sources/bpf-next/kernel/trace/tracing_map.h`
- Purpose: public data model and API for `tracing_map`, including limits, element/layout structs, ops callbacks, and sort interfaces.
- Important symbols: `struct tracing_map`, `struct tracing_map_elt`, `struct tracing_map_field`, `struct tracing_map_sort_key`, `struct tracing_map_ops`; macros `TRACING_MAP_ENTRY()` and `TRACING_MAP_ELT()` decode paged arrays.
- Dependencies/config: header assumes atomic64 support and page-sized paged arrays. Limits like `TRACING_MAP_KEYS_MAX`, `TRACING_MAP_FIELDS_MAX`, and `TRACING_MAP_VARS_MAX` shape all caller-visible capacity.
- Integration role: documents the contract expected by tracing clients: define fields first, initialize storage later, then insert/update/read/sort via exported helpers.
- Risks: several structure invariants are only implicit in comments, especially that at least one key and one value field are required before `tracing_map_init()`, and that sort field indices must match prior add calls.
- Study notes: the long overview comment is valuable; it explains why the table is 2x sparse, why elements are preallocated separately, and why sorting uses wrapper entries.

## `sources/bpf-next/kernel/trace/undefsyms_base.c`
- Purpose: deliberately references common compiler/tooling-generated symbols so undefined-symbol analysis for the `simple_ring_buffer`/pKVM subset can ignore them safely.
- Important symbols: `undefsyms_base()` touches `memset`, `memcpy`, `cmpxchg`, `WARN_ON`, and page-aligned storage.
- Dependencies/config: depends only on basic atomic/string/page headers; the comment says the hypervisor build lacks access to all kernel symbols.
- Integration role: acts as a baseline symbol sink rather than runtime logic; likely used by build/tooling to distinguish harmless undefined references from real missing dependencies.
- Risks: almost none at runtime, but the file’s intent is tooling-facing, so accidental “cleanup” could break symbol-audit workflows.
- Study notes: treat this as a linker/toolchain artifact file, not subsystem behavior.

## `sources/bpf-next/kernel/tracepoint.c`
- Purpose: central tracepoint probe registration/removal logic, including probe array management, static-key/static-call transitions, SRCU/RCU lifetime handling, and module tracepoint bookkeeping.
- Important symbols: `func_add()`/`func_remove()` rebuild probe arrays; `tracepoint_add_func()` / `tracepoint_remove_func()` manage state transitions; `release_probes()` frees old arrays via SRCU or tasks-trace RCU; module support is under `CONFIG_MODULES`.
- Dependencies/config: relies on tracepoint descriptors exported by linker sections, static keys/calls, `DEFINE_SRCU_FAST(tracepoint_srcu)`, and optional syscall-tracepoint support via `CONFIG_HAVE_SYSCALL_TRACEPOINTS`.
- Integration role: this is the core fanout manager all tracepoint users depend on; it keeps callsites fast when zero or one probe is registered and coordinates safe transitions as handlers change.
- Risks: transition logic is intricate, especially `TP_TRANSITION_SYNC_*` snapshots guarding 1↔0↔1 and N↔2↔1 cases; allocation failure during removal degrades to `tp_stub_func`, which is correct but subtle; module teardown correctness depends on notifier users unregistering probes in time.
- Study notes: focus on `nr_func_state()` and the state-specific branches in add/remove. They explain why tracepoints can optimize single-probe static calls without use-after-free races.

## `sources/bpf-next/kernel/tsacct.c`
- Purpose: taskstats/system-accounting helpers for basic and extended per-task accounting, including elapsed times, CPU times, IDs, fault counts, and memory/io integrals.
- Important symbols: `bacct_add_tsk()` fills core `taskstats`; `xacct_add_tsk()` populates extended fields under `CONFIG_TASK_XACCT`; `acct_update_integrals()` / `acct_account_cputime()` maintain memory-time integrals.
- Dependencies/config: uses scheduler cputime helpers, task/mm state, namespaces for UID/GID/PID translation, and optional `CONFIG_TASK_IO_ACCOUNTING`.
- Integration role: feeds the taskstats/accounting ABI with normalized microsecond/KB-oriented values derived from task and mm state.
- Risks: units are easy to misread (`pages-nsec/1024` converted later, microseconds vs seconds fields); `ac_btime` clamps to `U32_MAX` while `ac_btime64` preserves full range; integral accounting is skipped for kthreads/tasks without `mm`.
- Study notes: `bacct_add_tsk()` is the main ABI packer; the integral helpers are incremental maintenance for fields that `xacct_add_tsk()` later reports.

## `sources/bpf-next/kernel/ucount.c`
- Purpose: per-user-namespace/per-uid accounting object management for namespace counts, inotify/fanotify-type counts, and rlimit-style hierarchical counters.
- Important symbols: `struct ucounts init_ucounts`; `alloc_ucounts()`/`put_ucounts()` manage hashed objects; `inc_ucount()`/`dec_ucount()` traverse the namespace ancestry chain; `inc_rlimit_get_ucounts()` and friends manage refcount-coupled rlimit counters.
- Dependencies/config: uses an RCU-protected nulls hash table keyed by `(user_ns, uid)`, sysctl registration under `CONFIG_SYSCTL`, and user namespace limit arrays.
- Integration role: supplies the generic counting substrate consumed by namespace creation code (`user`, `uts`, etc.) and per-user resource limit enforcement.
- Risks: ancestry updates must unwind correctly on partial failure; rlimit helpers intentionally couple count transitions with object references, which is subtle; sysctl table shape must stay synchronized with `UCOUNT_COUNTS`.
- Study notes: distinguish two layers: `ucount[type]` for bounded object counts and `rlimit[type]` for usage values. The former gates namespace/resource creation; the latter models hierarchical rlimit consumption.

## `sources/bpf-next/kernel/uid16.c`
- Purpose: 16-bit UID/GID compatibility syscalls that translate legacy ABI values to/from modern kernel credential and group representations.
- Important symbols: wrappers like `SYSCALL_DEFINE3(chown16, ...)`, `set*16`, `get*16`, `getgroups16`, `setgroups16`; helper conversions `groups16_to_user()` / `groups16_from_user()`.
- Dependencies/config: depends on high/low UID/GID conversion helpers, credentials/current user namespace, standard `__sys_*` credential mutators, and group management helpers.
- Integration role: preserves old userspace ABI while delegating all real semantics to modern kernel credential paths.
- Risks: conversion is namespace-aware and munged; invalid mappings return compatibility overflow values, so callers must not assume round-tripping; group import validates each mapped `kgid`.
- Study notes: almost every syscall is a thin adapter. The only materially interesting logic is in group list translation and the namespace-sensitive `getres*16` paths.

## `sources/bpf-next/kernel/uid16.h`
- Purpose: internal prototypes for modern `__sys_*` credential setters used by the 16-bit compatibility wrappers.
- Important symbols: declarations for `__sys_setuid`, `__sys_setgid`, `__sys_setreuid`, `__sys_setregid`, `__sys_setresuid`, `__sys_setresgid`, `__sys_setfsuid`, `__sys_setfsgid`.
- Dependencies/config: header is minimal and purely internal.
- Integration role: decouples `uid16.c` from direct syscall-definition internals while keeping the wrappers thin.
- Risks: prototype drift would silently break compatibility wrappers.
- Study notes: this file matters only as an ABI bridge header.

## `sources/bpf-next/kernel/umh.c`
- Purpose: kernel usermode-helper framework for preparing, launching, waiting on, throttling, and administratively disabling helper processes executed from kernel context.
- Important symbols: `call_usermodehelper_setup()`, `call_usermodehelper_exec()`, `call_usermodehelper()`; async/sync workers `call_usermodehelper_exec_async()` / `_sync()` / `_work()`; global disable state around `usermodehelper_disabled`, `running_helpers`, and `umhelper_sem`.
- Dependencies/config: uses workqueues, kernel creds, `kernel_execve`, freezer integration, sysctl capability masks under `CONFIG_SYSCTL`, and optional `CONFIG_STATIC_USERMODEHELPER`.
- Integration role: standard launch path for kmod and other kernel subsystems needing userspace execution, with centralized policy over credentials, affinity, and suspend-time blocking.
- Risks: ownership/freeing of `subprocess_info` is deliberately split between waiter and worker using `xchg(&complete, NULL)`; this is easy to break. Disable-depth and helper-count synchronization must prevent new launches during suspend without leaking in-flight helpers.
- Study notes: follow the lifetime carefully: setup allocates, exec queues work, worker forks thread and eventually `umh_complete()` either signals a waiter or frees state. The sysctl handlers only drop capabilities, never add them.

## `sources/bpf-next/kernel/unwind/Makefile`
- Purpose: build rule for user-unwind support objects.
- Important symbols/config: `obj-$(CONFIG_UNWIND_USER) += user.o deferred.o`.
- Dependencies/config: both runtime files are compiled only when `CONFIG_UNWIND_USER` is enabled.
- Integration role: couples generic user unwinding and deferred-unwind infrastructure into the kernel build.
- Risks: none beyond config gating.
- Study notes: useful anchor for understanding that `deferred.c` depends on `user.c`.

## `sources/bpf-next/kernel/unwind/deferred.c`
- Purpose: deferred user-space stack unwinding infrastructure, allowing non-faultable or NMI callers to request a user stack trace that is later produced in a safe task-work context.
- Important symbols: `unwind_deferred_request()` queues per-task work and returns a context cookie; `unwind_user_faultable()` populates/caches the trace; `process_unwind_deferred()` dispatches callbacks; `unwind_deferred_init()`/`cancel()` manage callback slots.
- Dependencies/config: relies on task work, per-task `unwind_info`, optional `CONFIG_ARCH_HAVE_NMI_SAFE_CMPXCHG`, `DEFINE_STATIC_SRCU(unwind_srcu)`, and the lower-level `unwind_user()` implementation.
- Integration role: bridges tracing/profiling contexts that cannot fault against later safe execution points, with callback multiplexing via bits in `unwind_mask`.
- Risks: bit allocation is globally finite (`unsigned long` minus reserved bits); cancellation clears bits across all threads and depends on SRCU grace periods; cookie generation assumes stable per-entry semantics and disabled interrupts.
- Study notes: key model is “request now, unwind at kernel exit, cache within one user→kernel entry context.” `UNWIND_PENDING` and `UNWIND_USED` distinguish queued work from cached-trace reuse.

## `sources/bpf-next/kernel/unwind/user.c`
- Purpose: generic user-stack unwinder front-end, currently using frame-pointer-based unwinding when supported.
- Important symbols: `unwind_user()` loops frames into `struct unwind_stacktrace`; `unwind_user_start()` seeds IP/SP/FP/word size from pt_regs; `unwind_user_next_fp()` and `unwind_user_next_common()` implement frame advancement.
- Dependencies/config: depends on arch macros/helpers such as `ARCH_INIT_USER_FP_FRAME`, `frame_pointer(regs)`, `unwind_user_word_size(regs)`, and optional `CONFIG_COMPAT` for 32-bit word access.
- Integration role: supplies the actual faultable unwind engine used directly or via deferred unwinding.
- Risks: only frame-pointer unwinding is visible here, so coverage depends on compiler/arch support; bad user stack alignment or corrupted FP chains end unwinding quickly with `-EINVAL`.
- Study notes: the design is extensible via `available_types` bitmask, but only `UNWIND_USER_TYPE_FP` is implemented in this file.

## `sources/bpf-next/kernel/up.c`
- Purpose: uniprocessor implementations of SMP-style helper APIs.
- Important symbols: `smp_call_function_single()`, `smp_call_function_single_async()`, `on_each_cpu_cond_mask()`, `smp_call_on_cpu()`.
- Dependencies/config: assumes only CPU 0 exists; uses local IRQ disable and optional `hypervisor_pin_vcpu()`.
- Integration role: provides API-compatible stubs so generic code can call SMP helpers even on UP kernels.
- Risks: callers passing nonzero CPU receive `-ENXIO`; semantics intentionally mimic SMP conditions by disabling preemption/IRQs where needed.
- Study notes: this file is mostly semantic compatibility glue.

## `sources/bpf-next/kernel/user-return-notifier.c`
- Purpose: per-CPU registration and firing of callbacks that run when returning to userspace.
- Important symbols: `user_return_notifier_register()`, `user_return_notifier_unregister()`, `fire_user_return_notifiers()`, and per-cpu `return_notifier_list`.
- Dependencies/config: relies on per-cpu hlist storage and `TIF_USER_RETURN_NOTIFY` thread flag management.
- Integration role: lets subsystems defer atomic-context work until the user-return boundary on the same CPU.
- Risks: unregister must happen from atomic context and same CPU as registration; misuse would corrupt the per-cpu list or thread flag state.
- Study notes: very small API surface; the important invariant is CPU locality.

## `sources/bpf-next/kernel/user.c`
- Purpose: core “user cache” implementation providing `init_user_ns`, `root_user`, and hashed `struct user_struct` allocation/refcounting by global kuid.
- Important symbols: `init_user_ns` statically seeds the initial user namespace mappings; `alloc_uid()`, `find_user()`, `free_uid()` manage `user_struct`; `uidhash_table` stores cached users.
- Dependencies/config: uses slab cache `uid_cachep`, spinlock-protected hash chains, optional epoll per-user counters, and exports `init_binfmt_misc` when enabled.
- Integration role: supplies persistent per-user kernel accounting objects and the root namespace baseline used broadly across the kernel.
- Risks: hash/refcount paths mix IRQ-safe locking with RCU-freed task contexts; `free_uid()` must not accidentally run softirqs in the wrong state, hence the careful locking comment.
- Study notes: separate `user_struct` accounting from `user_namespace`; this file handles the former, while namespace hierarchy/limits live elsewhere.

## `sources/bpf-next/kernel/user_namespace.c`
- Purpose: user-namespace lifecycle, UID/GID/projid mapping logic, `/proc/*/{uid,gid,projid}_map` write/read handlers, setgroups policy, and namespace install/get-owner plumbing.
- Important symbols: `create_user_ns()`, `free_user_ns()`, `map_id_{down,up}` families, `map_write()`, `proc_*_map_write()`, `proc_setgroups_write()`, `userns_operations`.
- Dependencies/config: depends heavily on `ucounts`, security hooks, namespace trees, proc/seq infrastructure, idmap extent arrays, sorting/bsearch, and capability checks including `CAP_SETFCAP`.
- Integration role: this is the kernel’s authoritative implementation of nested user namespace creation and id translation, bridging credentials, procfs control files, and namespace switching.
- Risks: idmap permission rules are security-critical and intentionally subtle, especially `verify_root_map()` and `new_idmap_permitted()`; map publication uses memory barriers and must remain write-once; freeing walks parent chains asynchronously through work and RCU.
- Study notes: there are two major halves: namespace creation/destruction (`create_user_ns`, `free_user_ns`) and idmap maintenance (`map_write`, lookup helpers). The static/base-extents vs heap/sorted-extents split is important for performance and ABI scale.

## `sources/bpf-next/kernel/utsname.c`
- Purpose: UTS namespace cloning, reference/lifetime management, and proc-ns operations.
- Important symbols: `clone_uts_ns()`, `copy_utsname()`, `free_uts_ns()`, `utsns_get()/put()/install()`, `utsns_operations`.
- Dependencies/config: uses `ucounts`, `ns_common`, namespace tree registration, `uts_sem` protection for hostname fields, and a dedicated kmem cache with usercopy bounds.
- Integration role: provides per-namespace uname data isolation and the namespace object used by nsproxy/procfs.
- Risks: install requires `CAP_SYS_ADMIN` in both target and caller user namespaces; lifetime crosses RCU (`kfree_rcu`) and namespace-tree traversal, so ordering matters.
- Study notes: `copy_utsname()` is the main entry from clone/unshare paths; the rest is standard namespace object plumbing.

## `sources/bpf-next/kernel/utsname_sysctl.c`
- Purpose: sysctl interface for UTS strings (`hostname`, `domainname`, etc.), including namespace-relative data access and poll notification.
- Important symbols: `proc_do_uts_string()` wraps `proc_dostring()` with `uts_sem` handling; `uts_kern_table[]` defines the sysctls; `uts_proc_notify()` sends poll wakeups under `CONFIG_PROC_SYSCTL`.
- Dependencies/config: depends on current task’s `uts_ns`, sysctl infrastructure, and `uts_sem` locking.
- Integration role: exposes kernel/UTS names in `/proc/sys/kernel/*` while mapping requests to the caller’s active UTS namespace instead of the global initial namespace.
- Risks: comment notes parallel partial writes at nonzero offsets can theoretically race because the lock is dropped around `proc_dostring()` and writes are buffered.
- Study notes: `get_uts()` is the key rebasing trick: each table entry points into `init_uts_ns`, then gets translated to the current namespace’s corresponding field.

## `sources/bpf-next/kernel/vhost_task.c`
- Purpose: specialized kernel worker-task abstraction for vhost, with explicit stop semantics and SIGKILL handling.
- Important symbols: `struct vhost_task`; `vhost_task_create()`, `vhost_task_start()`, `vhost_task_wake()`, `vhost_task_stop()`; worker loop `vhost_task_fn()`.
- Dependencies/config: uses `copy_process()` with thread-like clone flags, completions, signal handling, and a mutex to serialize stop vs kill.
- Integration role: gives vhost a reusable task object that behaves like a user worker thread but stays under kernel control and supports custom cleanup on forced kill.
- Risks: stop/kill races are central; the code explicitly treats SIGKILL as ignorable if stop already won. Lifetime is tied to completion and `put_task_struct()` in `vhost_task_stop()`.
- Study notes: creation only allocates and clones; execution does not begin until `vhost_task_start()` calls `wake_up_new_task()`.

## `sources/bpf-next/kernel/vmcore_info.c`
- Purpose: builds the `VMCOREINFO` note and backing buffers used by crash dumps/kdump tools, and logs recoverable hardware-error metadata.
- Important symbols: global `vmcoreinfo_data`, `vmcoreinfo_note`, `vmcoreinfo_append_str()`, `crash_save_vmcoreinfo()`, `append_elf_note()`, `hwerr_log_error_type()`, init function `crash_save_vmcoreinfo_init()`.
- Dependencies/config: depends on arch hooks (`arch_crash_save_vmcoreinfo`, `paddr_vmcoreinfo_note`), kexec/crash infrastructure, kallsyms, and many `VMCOREINFO_*` macros to emit layout/symbol metadata.
- Integration role: serializes kernel build/runtime layout details into a note that postmortem tools parse to understand the crashed kernel’s data structures and symbols.
- Risks: fixed-size `VMCOREINFO_BYTES` buffer truncates with warning; safe-copy logic can redirect the active buffer at crash time; emitted metadata must stay synchronized with consumer expectations in crash analysis tools.
- Study notes: the init function is mostly a catalog of exported structure offsets/symbols. The actual note format logic is small: append text records into `vmcoreinfo_data`, then package them as an ELF note in `update_vmcoreinfo_note()`.
