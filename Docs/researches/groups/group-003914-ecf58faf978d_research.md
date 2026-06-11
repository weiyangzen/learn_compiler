## `sources/bpf-next/kernel/fork.c`
- Purpose: core process/thread creation and teardown path for the kernel. It allocates `task_struct`, kernel stacks, `mm_struct`, signal/fs/files state, validates clone flags, wires up pid/pidfd/cgroup/scheduler state, and exposes `fork`, `vfork`, `clone`, `clone3`, and `unshare`.
- Important symbols/config: global process accounting (`total_forks`, `nr_threads`, `max_threads`, `process_counts`), lifetime helpers (`dup_task_struct()`, `free_task()`, `__put_task_struct()`), memory helpers (`mm_init()`, `mm_alloc()`, `dup_mm()`, `mmput()`, `__mmdrop()`), clone engine (`copy_process()`, `kernel_clone()`), stack allocation split by `CONFIG_VMAP_STACK` and `THREAD_SIZE`, plus many config-gated fields (`CONFIG_MM_ID`, `CONFIG_SECCOMP`, `CONFIG_FUTEX_PRIVATE_HASH`, `CONFIG_SCHED_MM_CID`, etc.).
- Dependencies: deeply coupled to scheduler, mm, namespaces, cgroups, futex teardown (`futex_exit_release()` / `futex_exec_release()`), pidfd/pidfs, security hooks, ptrace, perf, io_uring, seccomp, uprobes, memcg, lockdep, and arch hooks like `copy_thread()` / `arch_dup_task_struct()`.
- Integration role: `copy_process()` is the central orchestration point; it sequences subsystem-specific `copy_*` helpers, then publishes the new task under `tasklist_lock`, then runs post-fork hooks (`cgroup_post_fork`, `sched_post_fork`, `perf_event_fork`, tracing). `mm_init()` also calls `futex_mm_init()`, tying futex-private-hash state to address-space lifetime.
- Risks: highly failure-path-heavy; correctness depends on exact cleanup ordering and lock/refcount discipline. There are many concurrency-sensitive transitions around lazy TLB cleanup, pidfd reservation, seccomp copy, vfork completion, and task visibility after `tasklist_lock`. Any edit here can introduce leaks, missed wakeups, refcount imbalance, or namespace/security bugs.
- Study notes: trace the hot path in order: `kernel_clone()` -> `copy_process()` -> `copy_mm()/copy_files()/copy_sighand()/copy_signal()` -> `copy_thread()` -> pid allocation -> publication under `tasklist_lock`. Separately study the destruction path `mmput()`/`__mmput()`/`__mmdrop()` and `__put_task_struct()` to understand ownership boundaries.

## `sources/bpf-next/kernel/freezer.c`
- Purpose: implements task freezing/thawing used by PM suspend and cgroup freezer paths.
- Important symbols/config: global freezer state via static key `freezer_active`, booleans `pm_freezing` and `pm_nosig_freezing`, lock `freezer_lock`, state helpers `freezing_slow_path()`, `frozen()`, `__refrigerator()`, `freeze_task()`, `__thaw_task()`, `thaw_process()`, and `set_freezable()`.
- Dependencies: task state bits (`TASK_FROZEN`, `TASK_FREEZABLE`, stopped/traced states), per-task flags (`PF_NOFREEZE`, `PF_SUSPEND_TASK`, `PF_KTHREAD`), OOM victim detection, kthread stop handling, signal wakeups, and cgroup freezer checks.
- Integration role: tasks opt in through `set_freezable()` / `try_to_freeze()`, freezer controllers test `freezing()`, and freezing transitions are serialized under `freezer_lock` plus task-local locks like `pi_lock` and sighand locks.
- Risks: task-state manipulation is subtle. `__set_task_frozen()` can only safely freeze specific states; waking and restoring saved state must not lose legitimate wakeups. Freezing tasks with lockdep depth is explicitly warned against.
- Study notes: the key model is “request freeze, force task into `TASK_FROZEN`, later restore `saved_state` or wake it.” Read `__refrigerator()` and `__restore_freezer_state()` together to understand the steady-state loop.

## `sources/bpf-next/kernel/futex/Makefile`
- Purpose: build manifest for the futex subsystem objects.
- Important symbols/config: `CONTEXT_ANALYSIS := y` and object list `core.o syscalls.o pi.o requeue.o waitwake.o`.
- Dependencies: standard kbuild aggregation; this file declares the source partitioning of futex internals.
- Integration role: shows subsystem decomposition: hashing/keying in `core.o`, syscall entry and futex2 in `syscalls.o`, PI in `pi.o`, requeue logic in `requeue.o`, and generic wait/wake paths in `waitwake.o`.
- Risks: no logic here, but build membership matters; missing an object would silently drop major futex functionality.
- Study notes: use this file as the map for reading order; `futex.h` plus these five `.o` files are the visible subsystem surface in this prompt.

## `sources/bpf-next/kernel/futex/core.c`
- Purpose: foundational futex infrastructure: hash tables, key derivation, private per-mm futex hash support, timeout setup, robust-list cleanup, futex exit/exec cleanup, and common queue primitives.
- Important symbols/config: global hash metadata `__futex_data`; per-mm private hash `struct futex_private_hash`; keying via `get_futex_key()`; bucket selection via `__futex_hash()` / `futex_hash()`; cleanup paths `futex_exec_release()` / `futex_exit_release()`; robust teardown `exit_robust_list()` and compat variant; optional fault injection under `CONFIG_FAIL_FUTEX`; optional per-mm private hash resizing under `CONFIG_FUTEX_PRIVATE_HASH`; NUMA/mempolicy placement under `CONFIG_FUTEX_MPOL`.
- Dependencies: mm (`struct mm_struct`, mmap locks, GUP, folios, anon/file mappings), inode lifetime/RCU, per-cpu refcounting, robust futex ABI structs, rtmutex/PI hooks, wait queues, prctl interface (`futex_hash_prctl()`), and exit hooks from `fork.c`.
- Integration role: every futex op passes through key generation and bucket lookup here. `futex_mm_init()` initializes per-mm hash state during `mm_init()`, and `futex_hash_free()` tears it down during mm destruction. Queue helpers like `futex_q_lock()` / `__futex_unqueue()` underpin wait/wake/requeue/PI code in other files.
- Risks: this file contains most of the subsystem’s lifetime and concurrency complexity. Notable sharp edges are page/mapping races in `get_futex_key()`, private-hash switchover using RCU plus dual per-cpu/atomic refcounts, robust-list walking of user memory, and exit-time PI cleanup. Incorrect ordering can produce lost wakeups, stale hash pointers, or user/kernel state divergence.
- Study notes: read in layers: `get_futex_key()` first, then hashing (`__futex_hash()`), then queue primitives, then robust/exit cleanup, then private-hash allocation/refcount migration. The big conceptual split is global hash vs optional per-mm private hash.

## `sources/bpf-next/kernel/futex/futex.h`
- Purpose: shared internal futex interface and core data structures for the futex implementation units.
- Important symbols/config: flag encoding (`FLAGS_*`, `futex_to_flags()`, `futex2_to_flags()`), validation helpers (`futex_flags_valid()`, `futex_validate_input()`), main structs (`futex_hash_bucket`, `futex_pi_state`, `futex_q`, `futex_vector`), queue helpers (`futex_queue()`, waiter counters), lock-order helpers (`double_lock_hb()` / `double_unlock_hb()`), and extern declarations for all subsystem entry points.
- Dependencies: public UAPI `<linux/futex.h>`, rtmutex, wake_q, compat/uaccess, cleanup macros, optional `CONFIG_PREEMPT_RT` rcuwait support, and arch futex atomics from `<asm/futex.h>`.
- Integration role: this is the contract between `core.c`, `waitwake.c`, `pi.c`, `requeue.c`, and `syscalls.c`. It encodes the futex-internal state machine in shared types such as `futex_q` and `futex_pi_state`.
- Risks: tiny helper semantics matter. `futex_hb_waiters_inc/dec/pending()` carry the memory-ordering contract that prevents lost wakeups; `futex_q` wake/unqueue conventions are relied on across files; wrong flag validation would mis-handle futex2 ABI.
- Study notes: learn `futex_q` fields and the waiter-counter barrier comments first; they explain most later locking behavior. The `DEFINE_CLASS` wrappers for `hb` and `private_hash` are also important for following scoped cleanup patterns in the `.c` files.

## `sources/bpf-next/kernel/futex/pi.c`
- Purpose: priority-inheritance futex slow paths, including PI state allocation/caching, owner attachment, kernel-side lock/unlock logic, and state repair when user/kernel ownership diverges.
- Important symbols/config: per-task cache helpers `refill_pi_state_cache()` / `alloc_pi_state()`, refcounted PI object management `get_pi_state()` / `put_pi_state()`, owner attachment `attach_to_pi_state()` / `attach_to_pi_owner()`, acquisition core `futex_lock_pi_atomic()` and `futex_lock_pi()`, unlock path `futex_unlock_pi()`, and consistency repair `fixup_pi_owner()` / `fixup_pi_state_owner()`.
- Dependencies: `rt_mutex` proxy locking, futex hash buckets and waiters, task lookup by vpid, task exit state (`futex_state`, `futex_exit_mutex`), user-space futex word atomics, and robust/exit cleanup defined in `core.c`.
- Integration role: used by `syscalls.c` for `FUTEX_LOCK_PI`, `FUTEX_UNLOCK_PI`, and by `requeue.c` for requeue-to-PI operations. It bridges the userspace futex word and the in-kernel `rt_mutex` owner/waiter model.
- Risks: the code explicitly handles many inconsistent states; comments enumerate valid/invalid combinations of waiter, `pi_state`, owner, TID, and `OWNER_DIED`. Edits here can break priority inheritance, deadlock detection, or owner-exit handling. Several paths intentionally drop and reacquire locks around faults/reschedules, so revalidation is mandatory.
- Study notes: start with the large state table comment, then read `futex_lock_pi_atomic()` and `futex_unlock_pi()`. Those two functions define the kernel/user synchronization model for PI futexes.

## `sources/bpf-next/kernel/futex/requeue.c`
- Purpose: implements futex requeueing, including complex `REQUEUE_PI` behavior where waiters move from a non-PI futex to a PI futex and may acquire the target lock during requeue.
- Important symbols/config: requeue state machine constants `Q_REQUEUE_PI_*`, shared initializer `futex_q_init`, bucket migration helper `requeue_futex()`, PI requeue coordination helpers (`futex_requeue_pi_prepare()`, `futex_requeue_pi_complete()`, `futex_requeue_pi_wakeup_sync()`), atomic handoff `futex_proxy_trylock_atomic()`, main entry `futex_requeue()`, and waiter-side completion `futex_wait_requeue_pi()`.
- Dependencies: futex bucket primitives, PI locking from `pi.c`, wait/wake helpers, `rt_mutex_start_proxy_lock()`, and PREEMPT_RT-specific `rcuwait`.
- Integration role: backs both legacy `FUTEX_REQUEUE` / `FUTEX_CMP_REQUEUE` and PI-aware variants. It is the handshake layer between normal futex waiting and PI lock transfer used by condition-variable style patterns.
- Risks: this is one of the most fragile files. It manages two hash buckets, optional PI-state creation, early wakeups, proxy locking, and PREEMPT_RT constraints where hb locks may sleep. The explicit requeue state machine prevents waiter/requeue races; changing it casually is dangerous.
- Study notes: read the opening PREEMPT_RT comment and the state-transition list carefully; that is the design. Then follow `futex_requeue()` for the requeue-side logic and `futex_wait_requeue_pi()` for the waiter-side synchronization.

## `sources/bpf-next/kernel/futex/syscalls.c`
- Purpose: syscall-facing futex ABI layer for classic futex, futex2-style calls, robust-list syscalls, timeout parsing, and command dispatch.
- Important symbols/config: robust-list syscalls (`set_robust_list`, `get_robust_list`, compat variants), central dispatcher `do_futex()`, timeout helpers `futex_cmd_has_timeout()` and `futex_init_timeout()`, legacy `futex` / `futex_time32`, futex2 parsing `futex_parse_waitv()`, futex2 timeout setup, and futex2 syscalls `futex_waitv`, `futex_wake`, `futex_wait`, `futex_requeue`.
- Dependencies: futex core helpers, time namespace conversion (`timens_ktime_to_host`), compat support, ptrace permission checks for robust-list access, and `futex_wait`/`wake`/`requeue`/PI implementations from other futex files.
- Integration role: this file translates user ABI into internal flags/structures and routes to the correct implementation. It is also the visible boundary between old futex ops and futex2-style vectorized/wider interfaces.
- Risks: ABI validation is strict and easy to break: timeout semantics differ by command, futex2 flags must be sanitized, and robust-list access is permission-checked under `exec_update_lock`. The legacy `do_futex()` path also overloads arguments in historically awkward ways.
- Study notes: use `do_futex()` as the opcode map for legacy behavior, then read `futex_parse_waitv()` and the futex2 syscalls for the newer API surface.

## `sources/bpf-next/kernel/futex/waitwake.c`
- Purpose: generic futex wait and wake paths, wake-op support, multi-wait support, and the core lost-wakeup ordering rules.
- Important symbols/config: the long ordering comment, wake helpers `__futex_wake_mark()` / `futex_wake_mark()`, wake entry `futex_wake()`, composite op `futex_wake_op()`, wait setup `futex_wait_setup()`, sleep helper `futex_do_wait()`, single wait `__futex_wait()` / `futex_wait()`, restart handling `futex_wait_restart()`, and multi-wait helpers `futex_wait_multiple_setup()` / `futex_wait_multiple()` / `futex_unqueue_multiple()`.
- Dependencies: futex hash/key helpers, wake_q, scheduler state transitions, freezer-aware wait state (`TASK_INTERRUPTIBLE|TASK_FREEZABLE`), restart blocks, and user-space atomic op support via arch hooks.
- Integration role: this is the common non-PI operational core used by both legacy and futex2 waits/wakes. Other futex files plug into it for PI, requeue, and syscall dispatch.
- Risks: correctness depends on the documented waiter-counter memory barriers. The code intentionally reads user memory under bucket locking to avoid absorbing wakeups incorrectly. Multi-wait setup is particularly subtle because it must enqueue several futexes without deadlocking or losing wake events.
- Study notes: start with the opening comment; it explains the entire waiter/waker memory-ordering contract. Then read `futex_wait_setup()` and `futex_wake()` as the canonical pair, and only after that study multi-wait support.

## `sources/bpf-next/kernel/gcov/Kconfig`
- Purpose: Kconfig surface for GCOV-based kernel profiling.
- Important symbols/config: `GCOV_KERNEL`, `ARCH_HAS_GCOV_PROFILE_ALL`, and `GCOV_PROFILE_ALL`; dependencies include `DEBUG_FS` and either `!ARCH_WANTS_NO_INSTR` or compiler support for `no_profile_fn_attr`.
- Dependencies: Kconfig feature gating, debugfs availability, compiler-family capabilities, and per-Makefile `GCOV_PROFILE*` knobs described in help text.
- Integration role: enables the gcov runtime in `kernel/gcov/` and defines how global or per-file profiling is requested from build rules.
- Risks: profiling entire kernel increases image size and runtime cost; help text warns that profiling non-linked files can cause linker errors. `GCOV_PROFILE_ALL` is intentionally architecture-gated.
- Study notes: the help text is operationally important: it documents the per-file and per-directory kbuild variables that activate or suppress instrumentation.

## `sources/bpf-next/kernel/gcov/Makefile`
- Purpose: build rules for gcov runtime support objects.
- Important symbols/config: `ccflags-y` defines `SRCTREE` and `OBJTREE`; outputs are `base.o`, `fs.o`, plus compiler-specific pieces `gcc_base.o`, `gcc_4_7.o`, or `clang.o`; specific warning suppressions are applied to compiler-adapter sources.
- Dependencies: compiler selection via `CONFIG_CC_IS_GCC` / `CONFIG_CC_IS_CLANG`, and kbuild flag propagation.
- Integration role: separates common gcov logic from compiler-specific readers/emitters and exposes source/tree path macros to the gcov code.
- Risks: compiler split is structural; wrong object selection would break gcov metadata interpretation for that toolchain.
- Study notes: this file indicates that `base.c` is only part of the subsystem; compiler adapters are elsewhere and likely define the lower-level `gcov_info_*` and event plumbing used here.

## `sources/bpf-next/kernel/gcov/base.c`
- Purpose: common gcov runtime bookkeeping: global profiling registry synchronization, event replay/enablement, binary number serialization helpers, and module-unload cleanup.
- Important symbols/config: global `gcov_events_enabled`, mutex `gcov_lock`, event switch `gcov_enable_events()`, serialization helpers `store_gcov_u32()` / `store_gcov_u64()`, and module notifier `gcov_module_notifier()` with `gcov_init()` under `CONFIG_MODULES`.
- Dependencies: `gcov.h` APIs such as `gcov_info_next()`, `gcov_event()`, `gcov_info_within_module()`, `gcov_info_unlink()`, plus module notifier infrastructure and scheduler `cond_resched()`.
- Integration role: provides the shared registry/event layer used by the gcov profiling subsystem. Module unload support prunes profiling records and optionally emits removal events.
- Risks: registry walking and unlinking are mutex-protected, but event timing matters; `gcov_enable_events()` explicitly replays prior registrations because some consumers may not be ready early in boot/module load.
- Study notes: this file is small but central to lifecycle semantics. Focus on when events are emitted (`GCOV_ADD` replay on enable, `GCOV_REMOVE` on module unload) and on the gcov binary-format helpers, which are endian/native-layout sensitive by design.
