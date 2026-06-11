## `sources/pkg-config/glib/glib/gtestutils.c`
Purpose: core implementation of GLib’s test framework runtime. It owns test registration/execution, CLI parsing, reproducible RNG seeding, TAP/debug logging, assertion reporting, subprocess trapping, and test-file path helpers.

Important symbols/configuration:
- Global mutable state such as `mutable_test_config_vars`, `test_suite_root`, `test_paths`, `test_run_seedstr`, `test_log_fd`, trap buffers/status, and file-dir roots (`G_TEST_SRCDIR`, `G_TEST_BUILDDIR` fallback logic).
- Test tree types: `GTestCase`, `GTestSuite`, `DestroyEntry`.
- Execution/logging entry points: `g_test_init()`, `g_test_run()`, `g_test_run_suite()`, `g_test_add_vtable()`, `test_case_run()`, `g_test_log()`.
- Subprocess/trap machinery: `g_test_trap_fork()`, `g_test_trap_subprocess()`, `wait_for_child()`, `g_test_trap_assertions()`.
- Internal binary log protocol: `g_test_log_dump()`, `g_test_log_extract()`, `GTestLogBuffer` helpers.
- Assertion sink: `__glib_assert_msg` captures the last assertion string for postmortem/core-dump tooling.

Dependencies/integration:
- Pulls in many GLib subsystems: logging, strings, timers, random, main loop, spawn, pattern matching, file utils.
- Uses platform-specific process APIs: `fork()/pipe()/dup2()/wait`, `g_spawn_async_with_pipes()`, Windows `TerminateProcess`.
- Serves as the implementation behind the public macros and APIs in `gtestutils.h`.

Risks:
- Global singleton state means the framework is process-global and effectively single-run (`g_test_run_once`), not structured for concurrent independent harness instances.
- `g_test_log_send()` retries on `EINTR` but does not handle short writes; log records to `test_log_fd` can be truncated on partial writes.
- `g_test_trap_reached_timeout()` returns `test_trap_last_status != G_TEST_STATUS_TIMED_OUT`; by name/docs it appears the comparison should likely be `==`.
- `g_test_set_nonfatal_assertions()` only flips `test_nonfatal_assertions` in this visible subset; the visible assertion/reporting paths still abort, so nonfatal behavior must be implemented elsewhere or is incomplete here.
- `g_test_trap_fork()` is Unix-only and deprecated; fork-without-exec in multithreaded processes is inherently fragile.
- Subprocess name skipping is string-based (`"/subprocess"` substring), so naming convention directly affects scheduling.

Study notes:
- The test suite tree is assembled dynamically from absolute `/a/b/c` paths by splitting into nested `GTestSuite`s and a final `GTestCase`.
- Each test case reseeds the RNG from the run seed before execution, giving reproducibility while isolating tests from one another.
- `g_test_get_filename()` is testcase-scoped: it appends allocations to a per-test atomic free-list and rejects use outside testcase execution.

## `sources/pkg-config/glib/glib/gtestutils.h`
Purpose: public test-framework API and macro surface for assertions, test registration, subprocess trapping, seeded randomness, log decoding, and test data file lookup.

Important symbols/configuration:
- Assertion macros: `g_assert_cmpstr/int/uint/hex/float`, `g_assert_no_error`, `g_assert_error`, `g_assert_true/false/null`, `g_assert`, `g_assert_not_reached`.
- Test-mode query macros are thin views over `g_test_config_vars`: `g_test_initialized()`, `g_test_quick()`, `g_test_perf()`, `g_test_undefined()`, etc.
- Registration helpers: `g_test_add()`, `g_test_add_func()`, `g_test_add_data_func()`, `g_test_add_data_func_full()`.
- Trap APIs and flags: deprecated `GTestTrapFlags`, current `GTestSubprocessFlags`, and `g_test_trap_assert_*` macros.
- Internal/public ABI structures: `GTestConfig`, `GTestLogType`, `GTestLogMsg`, `GTestLogBuffer`, `GTestFileType`.

Dependencies/integration:
- Depends on GLib message/error/string/list headers.
- Most macros delegate to implementation functions in `gtestutils.c`; `g_test_add()` does typed fixture adaptation via a casted `g_test_add_vtable()` call.

Risks:
- The assertion macros expand to aborting/reporting helpers; callers must understand that most failures terminate unless nonfatal support is enabled elsewhere.
- `g_test_add()` relies on function-pointer casting for typed fixtures; that is intentional for C ergonomics but not type-safe at the ABI level beyond matching conventions.
- Public macros expose `g_test_config_vars` layout indirectly, so the `GTestConfig` fields are part of the practical API contract.

Study notes:
- This header mixes end-user API with semi-internal and explicitly “internal ABI” entry points used by tools like `gtester`.
- `GMutex`/`GCond`-style zero-init conventions are mirrored here in `G_ONCE_INIT`/`G_PRIVATE_INIT` patterns elsewhere in GLib.

## `sources/pkg-config/glib/glib/gthread-posix.c`
Purpose: POSIX backend for GLib threading primitives. It implements low-level mutexes, recursive mutexes, RW locks, condition variables, TLS keys, and native thread creation/join/exit on top of `pthread`.

Important symbols/configuration:
- Low-level alloc/init helpers: `g_mutex_impl_new()`, `g_rec_mutex_impl_new()`, `g_rw_lock_impl_new()`, `g_cond_impl_new()`, `g_private_impl_new()`.
- Lazy backend object installation through atomic CAS in `g_mutex_get_impl()`, `g_rec_mutex_get_impl()`, `g_rw_lock_get_impl()`, `g_cond_get_impl()`, `g_private_get_impl()`.
- Thread backend hooks used by `gthread.c`: `g_system_thread_new()`, `g_system_thread_wait()`, `g_system_thread_exit()`, `g_system_thread_set_name()`.
- `GThreadPosix` extends `GRealThread` with `pthread_t`, `joined`, and a `GMutex lock`.

Dependencies/integration:
- Directly uses `pthread_*`, `sched_yield`, `prctl`, `sysconf`, standard libc allocation, and selected GLib utilities in higher-level thread management.
- This is the Unix-side implementation behind public APIs declared in `gthread.h` and orchestrated by `gthread.c`.

Risks:
- In `g_mutex_impl_new()`, the adaptive-mutex path stores `pattr = &attr` where `attr` is block-scoped; that pointer is invalid after the block, so this code path appears unsafe if compiled.
- Error handling is inconsistent: `GMutex`/`GCond` call `g_thread_abort()` on failures, but `GRecMutex`/`GRWLock` helpers often ignore pthread return codes.
- `g_cond_wait_until()` falls back to `pthread_cond_timedwait()` and explicitly “prays” the cond uses a monotonic clock; on platforms without monotonic condvars, wall-clock jumps can break timeout semantics.
- `g_private_impl_free()` exists, but the public model documented in headers says `GPrivate` keys are effectively static lifetime resources.

Study notes:
- The file separates “lowest-level no-GLib-recursion” primitives conceptually, but the thread-creation half does use GLib facilities; the warning mainly applies to mutex/cond/private internals.
- Lazy allocation means statically zero-initialized locks/conds are valid without explicit init, matching the public contract.

## `sources/pkg-config/glib/glib/gthread-win32.c`
Purpose: Windows backend for GLib threading primitives, supporting both native Vista+ SRWLock/CONDITION_VARIABLE APIs and an XP-era emulation path.

Important symbols/configuration:
- Dispatch table `GThreadImplVtable` abstracts native vs emulated lock/cond operations.
- Public primitive implementations (`g_mutex_*`, `g_rw_lock_*`, `g_cond_*`) are mostly thin wrappers through the vtable.
- Recursive mutexes use `CRITICAL_SECTION` with lazy allocation.
- TLS support uses `TlsAlloc` and a destructor list (`GPrivateDestructor`) to emulate POSIX-style TLS cleanup.
- XP compatibility layer provides `GThreadSRWLock`, `GThreadXpCONDITION_VARIABLE`, `GThreadXpWaiter`, and initialization via `g_thread_xp_init()`.
- Thread backend hooks: `_beginthreadex` thread creation, `WaitForSingleObject` join, `_endthreadex` exit.

Dependencies/integration:
- Integrates with `gthread.c` through `g_system_thread_*` hooks.
- Depends on `windows.h`, CRT threading APIs, and GLib support like `g_slice`, `g_win32_error_message`, `g_get_monotonic_time`.

Risks:
- `g_thread_abort()` passes `strerror(status)` and `function` in reverse order relative to the format string, so diagnostics are misleading.
- `g_cond_wait()` ignores the boolean return value from `SleepConditionVariableSRW`; failures on the native path would be silent.
- XP emulation relies on comments about weak barrier requirements and `volatile`/Interlocked patterns; correctness is tightly coupled to old Windows memory-model assumptions.
- `g_system_thread_set_name()` is a stub (`FIXME`), so thread names are not propagated on Windows in this snapshot.

Study notes:
- The ABI trick is that `GMutex`, `GRWLock`, and `GCond` are pointer-sized opaque storage, matching SRWLock/CONDITION_VARIABLE layout closely enough for zero-init use.
- `g_thread_win32_thread_detach()` explicitly replays TLS destructors until no non-NULL values remain, mirroring POSIX destructor iteration rules.

## `sources/pkg-config/glib/glib/gthread.c`
Purpose: platform-independent thread runtime built atop the per-OS backends. It implements one-time initialization, `GThread` lifecycle/refcounting, thread self/TLS handling, and processor-count discovery.

Important symbols/configuration:
- Global once state: `g_once_mutex`, `g_once_cond`, `g_once_init_list`.
- Per-thread storage: `g_thread_specific_private = G_PRIVATE_INIT (g_thread_cleanup)`.
- Thread creation lock: `G_LOCK_DEFINE_STATIC (g_thread_new)`.
- Main lifecycle APIs: `g_thread_new_internal()`, `g_thread_new()`, `g_thread_try_new()`, `g_thread_join()`, `g_thread_exit()`, `g_thread_self()`.
- One-time init APIs: `g_once_impl()`, `(g_once_init_enter)`, `(g_once_init_leave)`.

Dependencies/integration:
- Uses public synchronization primitives from `gthread.h`, but actual implementations come from `gthread-posix.c`/`gthread-win32.c`.
- Relies on `gthreadprivate.h` for `GRealThread` and system-thread hooks.
- Uses `gtestutils.h` for assertion-style diagnostics/macros.

Risks:
- `g_once_impl()` and `g_once_init_enter()` are lock/cond based; recursive initialization of the same `GOnce`/location will deadlock, as documented.
- `g_thread_exit()` only supports GLib-owned threads (`real->ours`); calling it from foreign threads turns into a fatal error.
- Synthetic `GRealThread` objects created by `g_thread_self()` for main/foreign threads are non-joinable and only safe for identity/TLS use.

Study notes:
- `g_thread_proxy()` uses the `g_thread_new` lock as a publish barrier so the child does not run user code before parent-side fields (`func`, `data`, `name`) are initialized.
- `g_thread_join()` consumes a reference; this is central to GLib’s ownership model for `GThread`.
- `g_get_num_processors()` prefers affinity-aware counts on Windows, then `sysconf(_SC_NPROCESSORS_ONLN)`, then `sysctl(HW_NCPU)`.

## `sources/pkg-config/glib/glib/gthread.h`
Purpose: public threading API/ABI header defining thread, lock, condition, TLS, and once-initialization types plus the exported function and macro surface.

Important symbols/configuration:
- Public opaque-ish ABI carriers: `GMutex`, `GRWLock`, `GCond`, `GRecMutex`, `GPrivate`, `GOnce`, `GThread`.
- Convenience lock macros: `G_LOCK_DEFINE`, `G_LOCK`, `G_UNLOCK`, `G_TRYLOCK`, with debug-logging variants under `G_DEBUG_LOCKS`.
- One-time init macros: `G_ONCE_INIT`, `g_once()`, GNUC-enhanced `g_once_init_enter/leave` wrappers with static assertions.
- TLS init macro: `G_PRIVATE_INIT(notify)`.
- Exported APIs for thread creation, locking, condvars, TLS, once, and processor count.

Dependencies/integration:
- Depends on `gatomic.h` and `gerror.h`.
- The small opaque storage layouts here must match platform backend expectations in `gthread-posix.c` and `gthread-win32.c`.

Risks:
- ABI compatibility depends on these struct/union sizes and zero-init behavior staying aligned with backend assumptions.
- Macro/function name overloading for `g_once_init_enter/leave` is deliberate but can be tricky when debugging preprocessed output.
- `G_LOCK_*` macros use global-symbol name mangling; they are simple but create process-global locks, not scoped objects.

Study notes:
- This header is where the “statically zero-initialized locks are valid” contract is established.
- `GPrivate` exposes a `notify` hook in its layout; the backends use that to install TLS destructors lazily.

## `sources/pkg-config/glib/glib/gthreadpool.c`
Purpose: implementation of GLib thread pools, including per-pool task queues, optional exclusivity, a shared global pool of idle worker threads, and idle-thread retention controls.

Important symbols/configuration:
- Internal struct `GRealThreadPool` extends public `GThreadPool` with `GAsyncQueue *queue`, `GCond cond`, thread counts, run-state flags, and optional sort callback.
- Global idle-pool state: `unused_thread_queue`, `unused_threads`, `max_unused_threads`, `kill_unused_threads`, `max_idle_time`, plus `wakeup_thread_marker`/`wakeup_thread_serial`.
- Core worker flow: `g_thread_pool_thread_proxy()`, `g_thread_pool_wait_for_new_task()`, `g_thread_pool_wait_for_new_pool()`, `g_thread_pool_start_thread()`.
- Public control APIs: create/push/free, max thread adjustments, sort function, and global idle-thread tuning.

Dependencies/integration:
- Built on `GAsyncQueue`, `GCond`, `GThread`, `g_usleep`, atomic ints, and queue-private mutex access (`_g_async_queue_get_mutex()`).
- Uses GLib threading primitives from `gthread.c`/backend files.

Risks:
- Global APIs like `g_thread_pool_set_max_unused_threads()` and `g_thread_pool_set_max_idle_time()` assume `unused_thread_queue` exists; if called before any pool is created, visible code can dereference `NULL`.
- Correctness depends heavily on `GAsyncQueue` length semantics, especially negative lengths representing waiting threads; this is tight internal coupling.
- Shutdown logic is subtle: sentinel stop items (`GUINT_TO_POINTER (1)`) rely on pool state to avoid invoking user callbacks, which makes reasoning about teardown nontrivial.
- Non-exclusive workers can leave a pool after 0.5s idle and re-enter the global queue, so task locality is intentionally weak.

Study notes:
- Exclusive pools eagerly create `max_threads` workers; shared pools create/reuse threads on demand.
- `g_thread_pool_free()` has two axes: `immediate` controls whether queued tasks are abandoned, and `wait_` controls whether the caller blocks for completion.
- Sorting is queue-level only; with multiple workers, execution order is still best-effort.

## `sources/pkg-config/glib/glib/gthreadpool.h`
Purpose: public API header for GLib thread pools.

Important symbols/configuration:
- Public `GThreadPool` struct exposes only `func`, `user_data`, and `exclusive`; callers must treat it as non-copyable because the real implementation is larger.
- Exported management APIs: `g_thread_pool_new/free/push`, `g_thread_pool_unprocessed`, `g_thread_pool_set_sort_function`, `g_thread_pool_set_max_threads`, thread-count queries, and global idle-thread tuning.

Dependencies/integration:
- Depends only on `gthread.h`.
- Backed by `gthreadpool.c` and, transitively, `GThread`/`GAsyncQueue`.

Risks:
- The public struct is only a prefix of the real implementation; copying or stack-embedding it would be invalid despite the visible fields.
- Global idle-thread controls affect all non-exclusive pools process-wide, not a single pool.

Study notes:
- The header is intentionally minimal; nearly all lifecycle/state semantics live in the `.c` file.

## `sources/pkg-config/glib/glib/gthreadprivate.h`
Purpose: internal thread-runtime declarations shared between `gthread.c` and the platform backends.

Important symbols/configuration:
- `GRealThread` extends public `GThread` with `ref_count`, `ours`, `name`, and `retval`.
- Declares backend hooks: `g_system_thread_new/free/wait/exit/set_name`.
- Declares internal entry points: `g_thread_new_internal()` and `g_thread_proxy()`.

Dependencies/integration:
- Includes `deprecated/gthread.h`, indicating this header is private/internal and tied to GLib’s internal struct view of `GThread`.
- Central bridge between public thread abstractions and OS-specific implementations.

Risks:
- `GRealThread` layout is private but load-bearing across multiple C files; any ABI drift between this header and backend casting code would be catastrophic.
- `ours` is the key guard separating GLib-created threads from foreign threads; misuse would break join/exit behavior.

Study notes:
- This file is the narrow waist of the threading subsystem: public API above, per-platform thread machinery below.
