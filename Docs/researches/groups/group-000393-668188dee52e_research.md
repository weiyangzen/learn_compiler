## `sources/binutils-gdb/gdb/testsuite/gdb.threads/stop-with-handle.c`
Purpose: minimal multithreaded inferior for stop-handling tests; main creates one worker and repeatedly calls `breakpt()`. Important symbols: global `pthread_t the_thread`, `thread_worker`, `spawn_thread`, `breakpt`, `alarm(10)`. Dependencies/role: `pthread`, `sleep`, `alarm`; keeps another thread alive while GDB stops at a stable breakpoint site. Risks/study notes: infinite loops are intentional and bounded only by the watchdog alarm.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/sw-watchpoint-step-over-bp-with-threads.c`
Purpose: exercises stepping over a breakpoint while a software watchpoint on `watched_global` exists and another thread is running. Important symbols: `threads_started_barrier`, `thread_func`, `dummy`, `watched_global`, `gdb_watchdog(30)`. Dependencies/role: relies on `pthread_barrier_*` and the local `gdb_watchdog.h`; barrier ensures both threads are scheduled before the watched increment. Risks/study notes: test timing depends on the barrier and the exact instruction range between `break here start` and `break here end`.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/switch-threads.c`
Purpose: tiny two-thread program for thread switching around repeated `foo()` calls. Important symbols: `foo`, `thread_func`, `pthread_create`, `pthread_join`. Dependencies/role: plain `pthread` program with identical call sites in worker and main to give GDB two simple thread contexts. Risks/study notes: no explicit assertions or watchdog; success is just normal completion.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/thread-bp-deleted.c`
Purpose: tests behavior when a thread-related breakpoint is deleted while threads synchronize and the inferior later spins. Important symbols: `barrier_wait`, volatile `do_spin`, `breakpt`, `spin`, `barrier`. Dependencies/role: uses `pthread_barrier_t` plus `sleep` to create a long async window after threads exit. Risks/study notes: `spin` can run for up to 300 seconds unless GDB writes `do_spin = 0`.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/thread-execl.c`
Purpose: tests `exec` triggered from a non-main thread. Important symbols: static `image`, `thread_execler`, `execl(image, image, "1", NULL)`, `argc > 1` guard. Dependencies/role: `pthread` plus `execl`; the extra argv prevents recursive re-exec. Risks/study notes: if `execl` fails the thread aborts the process, which is appropriate for a debugger test.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/thread-specific-bp.c`
Purpose: simple thread-specific-breakpoint target with one worker and one post-join call in main. Important symbols: `start`, `end`, `pthread_create`, `pthread_join`. Dependencies/role: minimal `pthread` control flow so GDB can bind a breakpoint to a specific thread/event. Risks/study notes: no synchronization beyond `join`; the worker returns immediately.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/thread-specific.c`
Purpose: stress target for thread-specific control using busy loops in main and a worker. Important symbols: `args`, `thread_function`, comments marking `last thread start`, `main loop`, `thread loop`. Dependencies/role: raw `pthread_create` and unbounded increment loops keep both threads live for debugger interaction. Risks/study notes: `unsigned int args[1];` is indexed at `args[1]`, which is out of bounds and visible in the source; behavior depends on test harness tolerance.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/thread_check.c`
Purpose: checks breakpoints/single-stepping through thread functions while producing visible console output. Important symbols: `tf`, `sprintf`/`puts` messages, `unslept`, `N=2`. Dependencies/role: `pthread`, `sleep`, stdio; worker sleeps in an interruptible loop so GDB can observe execution before and after delay. Risks/study notes: output strings are part of observability; `errno.h` is included but not materially used.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/thread_events.c`
Purpose: triggers thread-start and thread-exit events with minimal extra logic. Important symbols: `threadfunc`, `after_join_func`, `pthread_create`, `pthread_join`. Dependencies/role: plain `pthread` plus `printf`; `after_join_func` gives a stable post-join location. Risks/study notes: failure paths call `exit(1)` after printing, so the program is deterministic.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/threadapply.c`
Purpose: target for `thread apply`-style tests with multiple workers stalled on a barrier. Important symbols: `NUM=5`, `args`, `mybarrier`, `thread_function`, comment `/* Break here */`. Dependencies/role: `pthread_barrier_init` plus per-thread `args` counters let the parent detect that all workers have started before entering another `thread_function` call on the main thread. Risks/study notes: workers never return a value explicitly; barrier release depends on the main thread calling `thread_function`.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/threadcrash.c`
Purpose: comprehensive crash/core target with threads in different end states: spinning, blocked in syscall, signal handler, and alt signal stack. Important symbols: `enum final_action`, `enum exec_location`, `job_description`, `global_barrier`, `setup_alt_stack`, `signal_handler`, `breakpt`, `crash_function`. Dependencies/role: heavy use of `pthread`, `sigaction`, `sigaltstack`, `pthread_kill`, `alarm`; designed so GDB can inspect stack/context variety at a breakpoint or after the forced crash. Risks/study notes: synchronization after the barrier is probabilistic (`sleep(MAIN_THREAD_DELAY)`), and signal-handler paths intentionally do work that would be unsafe in production but are acceptable for testing.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/threads-after-exec.c`
Purpose: verifies thread state handling after an `exec` launched from a worker. Important symbols: `program_name`, `thread_execler`, `execl`, `argc > 1` check. Dependencies/role: same pattern as `thread-execl.c`, but framed specifically around post-exec thread visibility. Risks/study notes: thread lifetime ends by process image replacement, not normal return.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/threxit-hop-specific.c`
Purpose: tests stepping/hopping over a thread-specific breakpoint after another thread exits. Important symbols: `thread_function` calls `pthread_exit`, `hop_me`, breakpoint comments at `hop_me()` and `exit(0)`. Dependencies/role: `pthread_join` ensures the created thread is gone before main crosses the breakpointed site. Risks/study notes: very small program; all debugger interest is in exact stop locations.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tid-reuse.c`
Purpose: tries to force or statistically encourage thread ID reuse. Important symbols: globals `tid_max`, `thread_counter`, `reuse_time`, `spawner_thread_func`, `linux_proc_get_pid_max`, hooks `after_count` and `after_reuse_time`. Dependencies/role: infinite create/join loop plus optional Linux `/proc/sys/kernel/pid_max` sampling to estimate how long to wait before reuse. Risks/study notes: timing is heuristic and OS-dependent; output line summarizes computed parameters for the harness.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-core.c`
Purpose: creates a core with a TLS variable present. Important symbols: `int __thread foo = 0xdeadbeef`, `thread_proc` aborts, `pthread_join`. Dependencies/role: `pthread` plus TLS storage; abort in the worker ensures a core reflects thread-local state. Risks/study notes: main never reaches normal completion if abort is enabled.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-main.c`
Purpose: main-side half of a TLS cross-object test. Important symbols: `__thread int i_tls = 2`, external `foo()`, comment that `foo` should return `2`, not `1`. Dependencies/role: depends on another compilation unit providing `foo`; validates that the current module’s TLS symbol is resolved, not the shared object’s similarly named one. Risks/study notes: `result` is incremented only to keep code live; it is not returned.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-nodebug-pie.c`
Purpose: TLS variable in a PIE/no-debug-info setting. Important symbols: `__thread int thread_local_var = 42`, `pthread_testcancel()`. Dependencies/role: forces link against pthread even with `--as-needed`; useful for symbol/TLS lookup tests without debug info. Risks/study notes: intentionally trivial runtime.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-nodebug.c`
Purpose: non-PIE variant of the same no-debug-info TLS access case. Important symbols: `thread_local_var`, `pthread_testcancel()`. Dependencies/role: simplest possible inferior carrying a TLS symbol in the binary. Risks/study notes: behavior difference versus PIE is entirely in build/link configuration, not source flow.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-sepdebug-main.c`
Purpose: main executable for split-debug TLS testing using C11 `thread_local`. Important symbols: `extern thread_local int var`, `pthread_testcancel`, return `var`. Dependencies/role: depends on `tls-sepdebug-shared.c`; also forces pthread linkage. Risks/study notes: requires C11 or later, as the comment notes.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-sepdebug-shared.c`
Purpose: shared-object definition side of the split-debug TLS test. Important symbols: `thread_local int var = 42`. Dependencies/role: provides the TLS symbol consumed by `tls-sepdebug-main.c`. Risks/study notes: no functions; all interest is in TLS symbol emission.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-shared.c`
Purpose: shared-object side of the `tls-main.c` test. Important symbols: `__thread int i_tls = 1`, `foo()`, `pthread_testcancel()`. Dependencies/role: intentionally defines a conflicting TLS symbol name so the main executable can verify correct namespace/module resolution. Risks/study notes: result value distinguishes main TLS (`2`) from shared TLS (`1`).

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-so_extern.c`
Purpose: defines exported TLS pointers for external-reference tests. Important symbols: `__thread void *so_extern`, `so_extern2`. Dependencies/role: no functions; paired with `tls-so_extern_main.c` to validate TLS address identity across threads. Risks/study notes: symbol visibility and per-thread storage are the point, not execution.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-so_extern_main.c`
Purpose: exercises reads/writes of external TLS variables from main and spawned threads. Important symbols: `extern __thread void *so_extern`, `so_extern2`, `tls_ptr`, `pthread_create`/`join`. Dependencies/role: paired with `tls-so_extern.c`; assigns each TLS variable its own address so GDB can inspect per-thread values. Risks/study notes: `tls_ptr(NULL)` is called both in main and workers to provide multiple thread contexts at the same source line.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-var-main.c`
Purpose: main executable for delayed-symtab TLS variable lookup tests. Important symbols: only `pthread_testcancel()`. Dependencies/role: intended to link against `tls-var.c`, which keeps the TLS variable in a separate compilation unit. Risks/study notes: all interesting state is outside this file.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls-var.c`
Purpose: defines a TLS variable in a different compilation unit. Important symbols: `__thread const char *tls_var = "hello"`. Dependencies/role: comment explicitly says the separate CU is to exercise delayed full symtab expansion. Risks/study notes: no code path; symbol placement is the test.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls.c`
Purpose: richer TLS test with three threads, per-thread computations, semaphores, and a cross-CU TLS reference. Important symbols: `__thread int a_thread_local`, `K::another_thread_local`, external `file2_thread_local`, `thread_local_val`, `another_thread_local_val`, semaphores `tell_main`/`tell_thread`, `spin`, `do_pass`. Dependencies/role: C++ source using pthreads and POSIX semaphores; threads compute deterministic TLS values, notify the main thread they are alive, and wait so GDB can inspect live TLS. Risks/study notes: semaphore waits handle `EINTR`; `function_referencing_file2_thread_local` and the external declaration are specifically for psymtab/symtab resolution coverage.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/tls2.c`
Purpose: second compilation unit for `tls.c` TLS cross-reference checks. Important symbols: external `a_thread_local`, defined `file2_thread_local`, `function_referencing_a_thread_local`. Dependencies/role: ensures both directions of cross-CU TLS references exist. Risks/study notes: functions are no-op self-assignments whose only purpose is symbol/reference materialization.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-follow-child-exec.c`
Purpose: tests following a `vfork` child that immediately `exec`s, when the `vfork` happens inside a thread. Important symbols: `program_name`, thread function `f`, `vfork`, `execl`. Dependencies/role: `pthread` plus `vfork`; post-exec path is guarded with `argc > 1`. Risks/study notes: using `vfork` in multithreaded code is intentionally test-oriented and not a production pattern.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-follow-child-exit.c`
Purpose: sibling test where the `vfork` child exits instead of execing. Important symbols: thread function `f`, `vfork`, `_exit(0)`. Dependencies/role: minimal threaded `vfork` case for follow-child/follow-parent debugger policy tests. Risks/study notes: same multithreaded `vfork` caveat as above.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-multi-inferior-sleep.c`
Purpose: passive child program for multi-inferior `vfork` tests. Important symbols: single `sleep(30)` in `main`. Dependencies/role: gives GDB time to manage multiple inferiors after an exec/fork event. Risks/study notes: intentionally inert.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-multi-inferior.c`
Purpose: repeated `vfork`/`waitpid` test with a breakpointable parent-side hook. Important symbols: `should_break_here`, loop over `NR_LOOPS`, `_exit(12)`, `waitpid` assertions. Dependencies/role: depends on compile-time `NR_LOOPS` from the harness; parent verifies child exit status before hitting the breakpoint site. Risks/study notes: build will fail unless `NR_LOOPS` is defined externally.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/vfork-multi-thread.c`
Purpose: reproduces a breakpoint-loss window around `vfork` in a non-main thread while the main thread is still runnable. Important symbols: volatile `release_vfork`, `release_main`, `vforker`, `should_break_here`. Dependencies/role: `pthread`, `vfork`, `waitpid`; comments document the exact GDB bug model around breakpoint removal/reinsertion in the shared address-space window. Risks/study notes: synchronization is intentionally simple spinning on volatile ints to preserve debugger-visible states.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork-child.c`
Purpose: shared `forkoff` implementation for tests that expect watchpoints to survive/transfer when following the child side of `fork`. Important symbols: `usr1_got`, `handler_usr1`, `forkoff`, `marker`, optional `THREAD` path. Dependencies/role: depends on `watchpoint-fork.h` globals like `var`, `thread`, and `step`; parent signals child on success so the child knows whether it should now hit the watched location. Risks/study notes: mixes signals, fork, and optionally threads; race handling is explicit and central to the test.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork-mt.c`
Purpose: multithreaded watchpoint/fork stress target covering validity before fork and after successive forks. Important symbols: volatile `var`, `step`, `thread`, `start`, `forkoff`, comments like `validity-thread-A/B` and `after-fork1/2-A/B`. Dependencies/role: shares `watchpoint-fork.h`; uses `sched_yield` loops to serialise thread progress so GDB can observe watchpoint replication/removal behavior. Risks/study notes: `FOLLOW_CHILD` changes behavior by recreating worker threads after fork in the child path.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork-parent.c`
Purpose: `forkoff` implementation for tests following the parent side of `fork`. Important symbols: `forkoff`, `var++`, `marker`, `wait`. Dependencies/role: parent waits for child exit and then reaches the watchpoint site that should still be armed. Risks/study notes: child deliberately must not trigger the retained watchpoint; debug-only sleeps reduce output races.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork-st.c`
Purpose: single-thread watchpoint/fork regression target. Important symbols: volatile `var`, `marker`, `forkoff`, `mark_exit`. Dependencies/role: simpler harness around the shared `forkoff` API from `watchpoint-fork.h`. Risks/study notes: sequence is intentionally linear: hit baseline watchpoint, fork, hit post-fork watchpoint, fork again, hit final watchpoint.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchpoint-fork.h`
Purpose: common interface/header for watchpoint-after-fork tests. Important symbols/config: `_GNU_SOURCE`, conditional `THREAD` exports for `step` and `thread`, extern `var`, `marker`, `forkoff`. Dependencies/role: coordinates both single-thread and multithread variants. Risks/study notes: the only logic is interface selection via `THREAD`.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchthreads-reorder.c`
Purpose: Linux-specific read-watchpoint reordering test that deliberately SIGSTOPs the tracing GDB and inspects `/proc` states. Important symbols: per-thread TIDs/conds/mutexes, `timed_mutex_lock`, `proc_string`, `state_wait`, `cleanup`, `thread1_rwatch`, `thread2_rwatch`. Dependencies/role: depends on Linux `/proc`, `gettid`, tracing-stop state strings, and watchpoint side effects from reading volatile globals. Risks/study notes: highly OS- and scheduler-dependent; designed to fail loudly on timeouts rather than hang.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchthreads.c`
Purpose: classic multi-thread watchpoint target where each thread increments its own slot in `args`. Important symbols: `NUM=5`, `args`, `thread_function`, deliberate `usleep(1)` on the watched line. Dependencies/role: simple `pthread` program whose source comments explain determinism and why `usleep` keeps the PC on the triggering line. Risks/study notes: main also calls `thread_function` directly for index `NUM`, so `args[NUM]` is the main-thread slot.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/watchthreads2.c`
Purpose: verifies that a watchpoint created after threads already exist propagates to all of them. Important symbols/config: `NR_THREADS`, `X_INCR_COUNT`, mutex `x_mutex`, shared `x`, gate `test_ready`, `thread_started()`. Dependencies/role: each thread blocks until the harness sets `test_ready`, then increments `x` under a mutex with diagnostic `printf`s. Risks/study notes: `thread_started` is a pure breakpoint anchor so GDB knows all threads are live before arming the watchpoint.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/wp-replication.c`
Purpose: similar to `watchthreads2.c` but aimed specifically at hardware watchpoint replication across threads. Important symbols/config: `NR_THREADS`, `X_INCR_COUNT`, externally defined `NR_TRIGGERS_PER_THREAD`, `hw_watch_count`, `watched_data[]`, `can_terminate`. Dependencies/role: threads iterate watched slots while holding `data_mutex`, then spin until termination is allowed to avoid losing stop events during thread exit. Risks/study notes: requires harness-provided macros and GDB-injected `hw_watch_count`; serialisation is deliberate to make hit accounting stable.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/actions-changed.c`
Purpose: straightforward tracepoint-actions target with repeated calls to `subr`, `subr2`, and `end`. Important symbols: `subr`, `subr2`, `end`, sequential call pattern in `main`. Dependencies/role: gives the trace tests multiple similar sites where actions can be changed mid-run. Risks/study notes: computation is intentionally trivial; only call ordering matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/actions.c`
Purpose: rich trace action testbed covering globals, arrays, structs, unions, recursion, locals, and a fast tracepoint label. Important symbols: many `gdb_*` globals, `gdb_recursion_test_ptr`, `gdb_c_test`, `gdb_asm_test`, `FAST_TRACEPOINT_LABEL(fast_tracepoint_loc)`. Dependencies/role: includes `trace-common.h`; populates complex data, recurses through a function pointer to force global-entry breakpoints, then clears state so collected trace data differs from final memory. Risks/study notes: comments explain PPC64LE global-entry behavior; the file is explicitly designed for collection semantics, not runtime usefulness.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/basic-libipa.c`
Purpose: do-nothing binary for libipa/basic trace plumbing tests. Important symbols: only `main` returning `0`. Dependencies/role: minimal inferior when the framework, not inferior logic, is under test. Risks/study notes: no instrumentation in the source.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/change-loc-1.c`
Purpose: primary object providing `func1` and `func` for tracepoint location-change tests. Important symbols: `func1`, `func`, `func4()`. Dependencies/role: includes `change-loc.h`, whose `func4` embeds the tracepoint label. Risks/study notes: local `y` is intentionally unused; the important effect is calling `func4` from one DSO/executable location.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/change-loc-2.c`
Purpose: secondary shared-object side for location-change tests. Important symbols: `func2` calling `func4()`. Dependencies/role: loaded dynamically so the same tracepoint label can appear in code that enters after `dlopen`. Risks/study notes: all logic is in the dynamic loading relationship, not function body complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/change-loc.c`
Purpose: main driver for tracepoint-location changes across a `dlopen`/`dlsym`/`dlclose` lifecycle. Important symbols: `marker`, `func(3)`, `func4()`, `dlopen("change-loc-2.sl")`, `dlsym("func2")`. Dependencies/role: `dlfcn.h` plus `change-loc.h`; `marker()` sites bracket before-load, after-load, and after-close states. Risks/study notes: returns `1`/`2` on loader failures, which the test harness can observe directly.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/change-loc.h`
Purpose: shared inline definition of the tracepointed helper. Important symbols: `func4`, `FAST_TRACEPOINT_LABEL(set_tracepoint)`. Dependencies/role: included by multiple C files so the same named tracepoint label appears in multiple code locations/modules. Risks/study notes: `static` function duplication is intentional for per-CU address variation.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/circ.c`
Purpose: simple circular-trace-buffer workload with many tiny functions. Important symbols: `n`, `testload[13]`, `func0`..`func9`, `begin`, `end`. Dependencies/role: sequentially touches state and calls many distinct functions to fill a circular buffer with predictable records. Risks/study notes: uses old-style K&R `main` declaration, which matters mostly for portability/build coverage.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/collection.c`
Purpose: broad trace-collection test over args, locals, register locals, static locals, globals, arrays, strings, arithmetic types, and struct pieces. Important symbols: typedefs `test_struct`/`test_array`, many globals, `args_test_func`, `local_test_func`, `reglocal_test_func`, `statlocal_test_func`, `globals_test_func`, `strings_test_func`. Dependencies/role: fills collectible data with distinct values, calls each test function, then zeros everything so collected traceframes are clearly distinguishable from end-state memory. Risks/study notes: uses classic C declarations and intentionally exercises tricky storage classes.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/disconnected-tracing.c`
Purpose: tiny target for disconnected tracing state and simple struct/global collection. Important symbols: `start`, `end`, global `struct foo foo`. Dependencies/role: minimal call sequence `start(); end();` gives the harness easy trace boundaries. Risks/study notes: almost all semantics come from the tracing mode, not the inferior.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/entry-values.c`
Purpose: checks trace/entry-value handling through `bar -> foo` with explicit assembler labels. Important symbols: `foo_label`, `bar_label`, `global1`, `global2`, `end`. Dependencies/role: labels expose exact PC anchors independent of source line mapping; globals change before the call chain to make entry-state inspection meaningful. Risks/study notes: `foo` ignores its args except for frame metadata purposes.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/ftrace-lock.c`
Purpose: verifies that fast tracepoint collection is serialized across threads. Important symbols: overriding `gdb_agent_gdb_collect`, `fail`, static `mutex`, `FAST_TRACEPOINT_LABEL(set_point)`, `NUM_THREADS`. Dependencies/role: depends on `trace-common.h` and the in-process agent symbol lookup behavior; if two threads enter collection concurrently, `pthread_mutex_trylock` fails and `fail()` marks the test. Risks/study notes: `NUM_THREADS` must be defined by the harness.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/ftrace.c`
Purpose: basic fast tracepoint target with repeated calls through `marker`. Important symbols: `globvar`, `FAST_TRACEPOINT_LABEL(set_point)`, inline asm label `four_byter`. Dependencies/role: `trace-common.h`; the extra asm emits a known-width instruction so tests can try shorter fast tracepoint encodings at a stable address. Risks/study notes: the architecture-specific asm is only emitted for i386 in this file.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/no-attach-trace.c`
Purpose: inert binary for trace commands that do not require attaching/running the inferior. Important symbols: only `main`. Dependencies/role: exists so GDB can parse symbols or create trace state without complex inferior behavior. Risks/study notes: no runtime hooks.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/pending.c`
Purpose: tests pending tracepoints across late-loaded DSOs. Important symbols: `pendfunc`, `marker`, `dlopen("pendshr2.sl")`, `dlsym("pendfunc2")`. Dependencies/role: initial calls hit code in one object, then another shared object is loaded and invoked. Risks/study notes: loader failure paths are explicit numeric returns.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/pendshr1.c`
Purpose: first shared-object/provider of a pending fast tracepoint label. Important symbols: `pendfunc`, `FAST_TRACEPOINT_LABEL(set_point1)`. Dependencies/role: linked before runtime so one pending location is immediately resolvable. Risks/study notes: function body exists only to host the label.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/pendshr2.c`
Purpose: second shared-object/provider of a pending fast tracepoint label, loaded later. Important symbols: `pendfunc2`, `FAST_TRACEPOINT_LABEL(set_point2)`. Dependencies/role: complements `pending.c` by making another traceable symbol appear only after `dlopen`. Risks/study notes: same intentionally empty body pattern.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/qtro.c`
Purpose: minimal trace run-object test with one subroutine and one end marker. Important symbols: `subr`, `end`. Dependencies/role: gives GDB two clean trace/break candidates with no side effects. Risks/study notes: trivial by design.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/range-stepping.c`
Purpose: constructs a single source line containing a label suitable for either trap or fast tracepoints during range stepping tests. Important symbols/config: `SYMBOL`, architecture-specific `NOP`, macro `LINE_WITH_FAST_TRACEPOINT`, global label `set_point`. Dependencies/role: uses inline asm to guarantee an instruction of sufficient size at a known source line. Risks/study notes: unsupported architectures fall back to empty `NOP`, so portability is explicitly incomplete.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/read-memory.c`
Purpose: tests reading collected vs non-collected memory values around tracepoints. Important symbols: `testglob`, `testglob_not_collected`, `constglob`, `constglob_not_collected`, `start`, `end`. Dependencies/role: increments selected globals before and during the traced interval so the harness can distinguish sampled memory classes. Risks/study notes: no synchronization or complex control flow.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/signal.c`
Purpose: signal-delivery trace target with nested/self-directed `SIGABRT`s. Important symbols: static `counter`, `handler`, `iterations`, `start(pid)`, `SA_NODEFER`. Dependencies/role: installs a reentrant signal handler and sends signals both before and during the traced region. Risks/study notes: `SA_NODEFER` is deliberate so the handler can be re-entered; useful for testing async event tracing.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/stap-trace.c`
Purpose: SystemTap USDT probe test with optional semaphores. Important symbols/config: `USE_PROBES`, `_SDT_HAS_SEMAPHORES`, `TEST`, `TEST2`, `STAP_PROBE1(test, user, x)`, `STAP_PROBE1(test, two, x)`. Dependencies/role: includes `<sys/sdt.h>` and asserts `_SDT_NOTE_TYPE == 3`, so it is tightly coupled to SystemTap v3 note format. Risks/study notes: semaphore-backed and semaphore-less builds are both supported through macros.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/status-stop.c`
Purpose: fills a trace buffer until tracing stops because the buffer is full. Important symbols: `buf[1024]`, `func1`, `func2`, `end`, loop of `10000` calls to `func2`. Dependencies/role: simple hot loop after an initial marker call provides many traceable events. Risks/study notes: actual stop reason comes from buffer limits, not program logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/strace.c`
Purpose: userspace static tracepoint test using UST markers. Important symbols: `trace_mark(ust, bar, ...)`, `trace_mark(ust, bar2, ...)`, `end`. Dependencies/role: depends on `<ust/marker.h>`; emits two marker calls with different argument shapes for string/number capture. Risks/study notes: local filler variables ensure `main` and the marker are at distinct addresses.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/tfile.c`
Purpose: generates synthetic trace files and can itself be traced. Important symbols: `start_trace_file`, `finish_trace_file`, `tfile_write_*`, `add_memory_block`, `adjust_function_address`, `write_basic_trace_file`, `write_error_trace_file`, `bin2hex`, globals `testglob`/`testglob2`. Dependencies/role: file-format-focused code that writes the textual header section and binary trace buffer records, including an end-of-buffer marker. Risks/study notes: architecture-aware function-address adjustment is ABI-relevant, especially Thumb and old PPC64 function descriptors.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/trace-break.c`
Purpose: checks interaction between ordinary breakpoints and fast tracepoint labels in the same function. Important symbols: `marker`, `FAST_TRACEPOINT_LABEL(set_point)`, `FAST_TRACEPOINT_LABEL(after_set_point)`, `end`. Dependencies/role: source comments explain that code before the label ensures `b marker` and `b set_point` land at different addresses. Risks/study notes: body is intentionally tiny to make stop-address assertions crisp.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/trace-buffer-size.c`
Purpose: tiny program for trace buffer size configuration tests. Important symbols: global `var`, `test_function`, `main` breakpoint comment. Dependencies/role: single function call before the breakpoint gives the harness a place to arm tracing and inspect size settings. Risks/study notes: no tracing helpers in source; build/harness behavior is what matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/trace-common.h`
Purpose/config: architecture abstraction for emitting a tracepoint-sized instruction sequence under a named global label. Important symbols: `SYMBOL`, `FAST_TRACEPOINT_LABEL(name)`, x86 helper `x86_trace_dummy`, per-arch asm snippets for x86/AArch64/PowerPC/s390. Dependencies/role: shared by many `gdb.trace` tests to guarantee patchable fast-tracepoint sites. Risks/study notes: unsupported architectures hard-fail with `#error`, so test portability is intentionally limited.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/trace-condition.c`
Purpose: tests tracepoint conditions on signed integer arguments of varying widths. Important symbols: `int64_t globvar`, `marker(int8_t, int16_t, int32_t, int64_t)`, `FAST_TRACEPOINT_LABEL(set_point)`. Dependencies/role: increments `globvar` and passes width-specific derived values so conditional expressions can distinguish truncation/sign-extension behavior. Risks/study notes: argument construction explicitly crosses 8/16/32/64-bit boundaries.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/trace-enable-disable.c`
Purpose: repeated execution over two fast tracepoint sites and a plain breakpoint site to test enable/disable transitions. Important symbols: `break_here`, labels `point_a` and `point_b`, loop to `100`. Dependencies/role: deterministic repetition gives the harness many chances to toggle tracepoints during execution. Risks/study notes: the interesting state is entirely in debugger-side enabling.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/trace-mt.c`
Purpose: minimal multi-threaded fast tracepoint target. Important symbols: `thread_function`, `FAST_TRACEPOINT_LABEL(set_point1)`, `end`, two-thread create/join loop. Dependencies/role: combines `pthread` with one tracepoint site executed concurrently by two workers. Risks/study notes: no explicit synchronization beyond `join`; concurrency is intentionally simple.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/trace-unavailable.c`
Purpose: simple target for unavailable-variable/stack-data inspection. Important symbols: `bar(int j, char *s)` with local `array`, `foo`, `marker`. Dependencies/role: `bar` creates locals that can become unavailable by the time later trace inspection happens. Risks/study notes: `s` is uninitialized in `main` before being passed, but the code never dereferences it.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/tracefile-pseudo-reg.c`
Purpose: tracefile target for pseudo-register/target-description handling on x86_64 AVX state. Important symbols: `register __v8si a asm("xmm15")`, inline asm label `traceme`, `dummy`, `end`. Dependencies/role: `<immintrin.h>` and named register binding ensure a known SIMD register carries test data at the traced call site. Risks/study notes: comment notes compatibility compromise between `ymm15` semantics and older GCC register-name support.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/tspeed.c`
Purpose: benchmark-style tracepoint overhead measurement using two identical loops, one with a tracepoint. Important symbols/config: `iters`, `max_iters`, `numtps`, `myclock`, `trace_speed_test`, breakpoint comments on `numtps` setup and post-run `sleep(1)`. Dependencies/role: computes per-iteration and per-tracepoint slowdown once total runtime enters a useful window. Risks/study notes: intentionally runs forever, doubling `iters` until measurement quality is acceptable; uses wall-clock microseconds, so noise handling is built in.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/unavailable-dwarf-piece.c`
Purpose: exercises unavailable-value rendering for DWARF piecewise locations, including bitfields. Important symbols: structs `s` and `t`, labels `foo_start_lbl`, `foo_end_lbl`, `bar_start_lbl`, `bar_end_lbl`, `end`, `dummy`. Dependencies/role: two functions accept composite-by-value arguments with different layouts so GDB can reason about partial availability. Risks/study notes: asm global labels are the precise anchors; the return values are unimportant.

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/unavailable.cc`
Purpose: large C++ target for partial/unavailable trace data display, including strings, inheritance, references, bitfields, large arrays, and overcollection regression cases. Important symbols: many globals (`g_const_string`, `g_structref`, `derived_*`, `virtual_partial`, `a/b/c`), `StructA`, `StructB`, `StructRef`, `local_test_func`, `reglocal_test_func`, `statlocal_test_func`, `globals_test_func`. Dependencies/role: initializes rich state, runs traceable functions, then clears memory so traceframe data differs from live data. Risks/study notes: comments explicitly call out overcollection hazards and reference/member-layout edge cases; this file is about debug-info semantics more than runtime behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/esc-match.py`
Purpose: emits ANSI-styled text one character at a time to stderr. Important symbols: `OUT = "\033[35;1mOUTPUT\033[m"`, `print_it()`. Dependencies/role: Python helper for TUI escape-sequence parsing/flush behavior. Risks/study notes: character-by-character stderr output is intentional to surface partial-escape handling bugs.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/flush-after-run.c`
Purpose: TUI/regression target checking output flushing and run-state cleanup via a marker file. Important symbols: `alarm(300)`, filename argument check, `stat`, `fopen`, `fprintf("Hello World\n")`, loop until the file is deleted. Dependencies/role: filesystem side effects let the harness coordinate and verify GDB behavior around run/stop/flush. Risks/study notes: aborts aggressively on any precondition failure; the file path is mandatory input.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/gdb.sh`
Purpose: shell helper that prints an intentionally odd escape sequence and waits for input. Important symbols: `printf "foo\033(%%5"`, `read -r _`. Dependencies/role: used to test TUI handling of malformed or incomplete terminal control sequences from a subprocess. Risks/study notes: output is intentionally not a normal, well-formed terminal sequence.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/main-one-line.c`
Purpose: one-line source file for TUI source display edge cases. Important symbols: single-line `main`. Dependencies/role: lets tests verify display, line highlighting, or navigation when source has no multiline structure. Risks/study notes: intentionally minimal.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/resize-3-foo.c`
Purpose: secondary compilation unit for TUI resize/source-switching tests. Important symbols: `foo`. Dependencies/role: paired with `resize-3-main.c` so the TUI can display/cross-reference more than one file. Risks/study notes: no logic beyond returning `0`.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/resize-3-main.c`
Purpose: main compilation unit for the same resize/source-switching tests. Important symbols: `main`, external `foo`. Dependencies/role: cross-file call provides a second source location for TUI layout changes. Risks/study notes: trivial runtime.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/source-search.c`
Purpose: source file with many numbered comment lines for TUI search/navigation tests. Important symbols: comments from line 21 to 125, `main`, trailing `/* Last line. */`. Dependencies/role: gives the TUI predictable searchable text and line positions. Risks/study notes: comments, not execution, are the primary payload.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/tailcall-debug.c`
Purpose: crafted source for tailcall/TUI debugging with manually adjusted DWARF. Important symbols: `global_var`, labels `callee_label`, `caller_label`, `main_label`, `callee`, `caller`. Dependencies/role: comments explain that external DWARF generation splits `caller` into two logical functions, so the source shape is intentionally matched to debug-info surgery. Risks/study notes: source alone does not show the split; the study point is the labeled call boundary.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/tailcall-msym.c`
Purpose: similar tailcall symbol-overlap test using manually added minimal symbols rather than custom DWARF. Important symbols: `global_var`, `callee`, `caller`, comment about fake `dummy_func`. Dependencies/role: provides code after the call so an overlapping synthetic symbol can cover that range. Risks/study notes: all tailcall complexity comes from external symbol injection, not source logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/tui-disasm-long-lines.c`
Purpose: produces a function with an extremely long identifier to stress TUI disassembly line wrapping. Important symbols/config: macro chain `LONGER_NAME`/`LONGER`, `LONGNAME1..3`, optional `SHORT_IDENTIFIERS`, function `LONGNAME3`. Dependencies/role: long symbol names affect rendered disassembly width, especially on startup when the function is near `main`. Risks/study notes: compile-time macro expansion size is the feature under test.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/tui-focus.c`
Purpose: inert binary for TUI focus/layout command testing. Important symbols: only `main`. Dependencies/role: keeps inferior behavior irrelevant while the UI is manipulated. Risks/study notes: none in source.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/tui-init-source.c`
Purpose: source file with numbered comments before and after `main` to test initial source-window fill and positioning. Important symbols: comments `01`..`20`, `main`. Dependencies/role: comment blocks provide deterministic visible content for screen matching. Risks/study notes: no runtime logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/tui-layout-asm-short-prog.S`
Purpose: very short assembly-only program for TUI assembly-layout tests. Important symbols/config: global `_start`, `.rept 5 nop`, conditional `.note.GNU-stack`. Dependencies/role: source has only a few instructions so the assembly window must handle short programs gracefully. Risks/study notes: stack-note syntax is arch/platform conditional.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/tui-layout.c`
Purpose: inert C program for TUI layout tests. Important symbols: only `main`. Dependencies/role: serves as a predictable inferior while layout is changed. Risks/study notes: none.

## `sources/binutils-gdb/gdb/testsuite/gdb.tui/tui-long-line.c`
Purpose: source-window test with a very long comment line. Important symbols: `main` and the oversized comment. Dependencies/role: checks horizontal clipping/wrapping behavior in a TUI source view. Risks/study notes: execution is irrelevant; the comment text is the payload.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/bad-include.xml`
Purpose: invalid target description include case. Important symbols/config: `<xi:include href="nonexistent.xml"/>`. Dependencies/role: tests XML include error reporting for missing files. Risks/study notes: not wrapped in `<target>`, so failure should happen immediately.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/core-only.xml`
Purpose: minimal target description that includes only core registers. Important symbols/config: `<target>` with `<xi:include href="core-regs.xml"/>`. Dependencies/role: depends on an external included file not shown here. Risks/study notes: this file only validates include chaining.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/extra-regs.xml`
Purpose: rich target description covering vectors, unions, structs, bitfields, flags, enums, and grouped registers. Important symbols/config: types `v4int8`, `v2int16`, `vecint`, `struct1`, `struct2`, `flags`, `mixed_flags`, enum `Z_values`, registers `extrareg`, `uintreg`, `vecreg`, `unionreg`, `structreg`, `bitfields`, `groupreg`. Dependencies/role: includes `core-regs.xml`, then extends it with extra features for XML/tdesc parsing and pretty-printing. Risks/study notes: deliberately mixes elided types, anonymous fields, and enum-backed flags to cover parser edge cases.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/inc-2.xml`
Purpose: intermediate include node. Important symbols/config: `<xi:include href="inc-body.xml"/>`. Dependencies/role: used by `includes.xml` to test nested include handling. Risks/study notes: no `<target>` wrapper here; include body validity matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/inc-body.xml`
Purpose: invalid-ish include body content for nested-include tests. Important symbols/config: `<architecture>invalid-body</architecture>`. Dependencies/role: supplies payload for `inc-2.xml`/`includes.xml`. Risks/study notes: whether this is accepted depends on the include context and parser expectations.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/includes.xml`
Purpose: top-level target description that exercises nested `xi:include`. Important symbols/config: `<target><xi:include href="inc-2.xml"/></target>`. Dependencies/role: chains through `inc-2.xml` to `inc-body.xml`. Risks/study notes: useful for testing include expansion order and validation.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/loop.xml`
Purpose: recursive-include error case. Important symbols/config: `<xi:include href="loop.xml"/>`. Dependencies/role: ensures the XML loader detects include cycles. Risks/study notes: self-reference is explicit and should not be expanded indefinitely.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/maint-xml-dump-01.xml`
Purpose: sample XML for maintenance/dump formatting tests, including comments and DOCTYPE retention. Important symbols/config: XML declaration, DOCTYPE, comment placement, one feature with register `r1`. Dependencies/role: checks round-tripping/preservation behavior more than semantics. Risks/study notes: comment text includes an expected normalized form.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/maint-xml-dump-02.xml`
Purpose: broader dump-format sample covering OSABI, vector, struct, bitfield, flags, and typed registers. Important symbols/config: `<osabi>Solaris</osabi>`, feature `abc`, feature `def.xyz`, `my_struct`, `bit_field`, `my_flags`, regs `r1`/`r2`. Dependencies/role: used to verify dumped XML preserves structure and inferred/default type commentary. Risks/study notes: comments document expected canonical types for omitted attributes.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/maint-xml-dump-03.xml`
Purpose: focused enum-plus-flags dump sample. Important symbols/config: enum `levels_type`, flags `flags_type`, register `flags`. Dependencies/role: small fixture for testing typed flag-field emission. Risks/study notes: useful for studying how enum-typed bitfields are represented in target descriptions.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/maint_print_struct.xml`
Purpose: XML fixture for maintenance printing/validation of struct and bitfield types. Important symbols/config: structs `two_fielded` and `bitfield`, registers `bad_reg1` and `bad_reg2`. Dependencies/role: tests how GDB prints or diagnoses mismatched `bitsize` versus composite layout. Risks/study notes: register names `bad_reg*` strongly suggest intentional invalidity.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/single-reg.xml`
Purpose: smallest useful target description with one register. Important symbols/config: feature `single`, reg `one` bitsize `32`. Dependencies/role: baseline parser fixture. Risks/study notes: minimal and unambiguous.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/tdesc-bogus.xml`
Purpose: malformed XML parse-error fixture. Important symbols/config: unterminated `<target>`. Dependencies/role: ensures parser reports not-well-formed documents. Risks/study notes: failure mode is structural, not semantic.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/tdesc-reload.c`
Purpose: inert executable for target-description reload tests. Important symbols: only `main`. Dependencies/role: lets the harness focus on tdesc replacement/reload behavior. Risks/study notes: no source-side hooks.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/tdesc-unknown.xml`
Purpose: target description containing unknown elements. Important symbols/config: nested `<unknown>`, `<something>`, `<tag/>`, `<other/>`, `<third>`. Dependencies/role: parser robustness/diagnostics fixture for unknown XML nodes. Risks/study notes: content is syntactically valid but semantically unsupported.

## `sources/binutils-gdb/gdb/testsuite/gdb.xml/trivial.xml`
Purpose: absolute minimum target description. Important symbols/config: `<target/>`. Dependencies/role: baseline acceptance case. Risks/study notes: no features or registers.

## `sources/binutils-gdb/gdb/testsuite/lib/aarch64-test-sme.c`
Purpose: runtime feature probe for AArch64 SME and supported streaming vector lengths. Important symbols/config: `HWCAP2_SME`, `PR_SME_SET_VL`, `PR_SME_GET_VL`, `get_svl_size`, `set_svl_size`, `supported_svl[5]`, `SVL_MIN/MAX`. Dependencies/role: Linux/AArch64-specific use of `getauxval` and `prctl`; leaves discovered lengths in locals for debugger inspection at `/* stop here */`. Risks/study notes: `supported_svl[5]` matches the power-of-two scan from 16 to 256 bytes; changing scan range would require resizing.

## `sources/binutils-gdb/gdb/testsuite/lib/aarch64-test-sve.c`
Purpose: runtime feature probe for AArch64 SVE and supported vector lengths. Important symbols/config: `HWCAP_SVE`, `PR_SVE_SET_VL`, `get_vl_size`, `set_vl_size`, `supported_vl[16]`, `VL_MIN/MAX/INCREMENT`. Dependencies/role: Linux/AArch64-specific `prctl` and `getauxval`; exposes results via locals at `/* stop here */`. Risks/study notes: unlike SME, vector lengths are scanned in fixed 16-byte increments.

## `sources/binutils-gdb/gdb/testsuite/lib/attributes.h`
Purpose/config: portability shim for `__attribute__((noclone))`. Important symbols: include guard `ATTRIBUTES_H`, `ATTRIBUTE_NOCLONE`, `__has_attribute`, C/C++ linkage wrappers. Dependencies/role: lets tests use `ATTRIBUTE_NOCLONE` even on compilers without the attribute. Risks/study notes: intentionally expands to nothing when unsupported.

## `sources/binutils-gdb/gdb/testsuite/lib/cl_util.c`
Purpose: OpenCL helper library for error strings, platform/device introspection, file loading, and binary dumping. Important symbols: `get_clerror_string`, `print_clinfo`, `read_file`, `save_program_binaries`. Dependencies/role: heavy `CL/cl.h` use plus stdio/alloc; intended as shared support for OpenCL tests. Risks/study notes: `save_program_binaries` has visible correctness issues: several `clGetProgramInfo` buffer-size arguments use `sizeof(pointer)` instead of array byte counts, and `free(sizes)` happens inside the per-device loop.

## `sources/binutils-gdb/gdb/testsuite/lib/cl_util.h`
Purpose/config: OpenCL helper declarations and error-checking macros. Important symbols: `CHK`, `CHK_ERR`, `get_clerror_string`, `print_clinfo`, `read_file`, `save_program_binaries`. Dependencies/role: central header for OpenCL host-side tests, abstracting platform include differences between Apple and non-Apple. Risks/study notes: `CHK_ERR` exits the process, so callers are expected to use it only in test-style code paths.

## `sources/binutils-gdb/gdb/testsuite/lib/compiler.c`
Purpose: preprocessor-driven Tcl fragment that identifies the active C compiler/version for the testsuite. Important symbols/config: `compiler_info`, branches for GCC, xlc, ARMCC, Clang, ICC/ICL, Intel LLVM. Dependencies/role: not a normal C program; the testsuite runs the preprocessor over it and `eval`s the result. Risks/study notes: semantics depend on compiler predefined macros and Tcl syntax embedded in C comments/text.

## `sources/binutils-gdb/gdb/testsuite/lib/compiler.cc`
Purpose: C++ twin of `compiler.c` for toolchains that distinguish `.c` and `.cc`. Important symbols/config: same `compiler_info` logic and compiler branches. Dependencies/role: identical preprocessor/Tcl mechanism, but compiled as C++ for compatibility coverage. Risks/study notes: comments explicitly explain why the duplicate exists.

## `sources/binutils-gdb/gdb/testsuite/lib/dg-add-core-file-count.sh`
Purpose: post-test helper that counts `*core*` files and injects a summary line into `gdb.sum`. Important symbols/config: portable glob-based counting, `sed -i''` insertion after `=== gdb Summary ===`. Dependencies/role: assumes it is run from `build/gdb/testsuite/` and normally via the Makefile. Risks/study notes: relies on POSIX shell behavior and a `sed -i''` form that is not equally portable across all sed implementations.

## `sources/binutils-gdb/gdb/testsuite/lib/gdb_watchdog.h`
Purpose/config: cross-platform watchdog helper that aborts a testcase after a timeout. Important symbols: `gdb_watchdog`, `_gdb_watchdog_msg`, Windows timer queue implementation, POSIX `SIGALRM` implementation. Dependencies/role: header-only support used by long-running tests to avoid hangs. Risks/study notes: installs a process-global alarm/signal handler on POSIX, so it is best suited to isolated test binaries.

## `sources/binutils-gdb/gdb/testsuite/lib/my-syscalls.S`
Purpose: hand-written Linux syscall wrappers with stable syscall instruction labels for debugger tests. Important symbols/config: arch-specific `SYSCALL` macro, labels `my_execve`, `my_execve_syscall`, `my_exit`, `my_exit_syscall`, support for x86_64/i386/aarch64/loongarch64. Dependencies/role: wraps raw syscalls so tests can break exactly on the syscall instruction. Risks/study notes: comments are explicit that only up to 3 args and non-returning syscalls are supported; ABI assumptions are architecture-specific.

## `sources/binutils-gdb/gdb/testsuite/lib/my-syscalls.h`
Purpose: declarations for the assembly syscall wrappers. Important symbols: `my_execve`, `my_exit`, note distinguishing `exit` from `exit_group`. Dependencies/role: companion to `my-syscalls.S`. Risks/study notes: interface is intentionally narrow.

## `sources/binutils-gdb/gdb/testsuite/lib/opencl_hostapp.c`
Purpose: generic OpenCL host program that loads a kernel source file, builds it, runs `testkernel`, and verifies results. Important symbols/config: required `CL_SOURCE` macro, `SIZE=16`, OpenCL objects (`platform`, `device`, `context`, `queue`, `program`, `kernel`, `buffer`), `kernel_build_opts`, `read_file`, `CHK`/`CHK_ERR`. Dependencies/role: shared host-side harness for OpenCL debugging tests; optionally supports extension-driven build defines for FP64/FP16. Risks/study notes: uses deprecated `clCreateCommandQueue` in newer OpenCL versions, and correctness depends on the external kernel source returning `0x1` in every output slot.

## `sources/binutils-gdb/gdb/testsuite/lib/pdtrace.in`
Purpose: portable shell implementation of a subset of DTrace tooling, generating either probe headers (`-h`) or ELF DOF objects (`-G`). Important symbols/config: tool variables (`NM`, `READELF`, `AS`, `STRIP`, etc.), probe collectors `f_collect_probes`/`f_collect_probes_args`, DOF builders `f_gen_dof_program`/`f_gen_dof_sect_header`, patcher `f_patch_objfile`, header generator `f_gen_header_file`. Dependencies/role: central binary-tooling script for USDT/static-probe tests, including object-file inspection, relocation parsing, ELF section rewriting, and probe-call patching. Risks/study notes: comments list strong limitations: one provider per `.d` file, x86/i386/x86_64 focus, fragile parsing assumptions, and black-magic stripping/patching behavior.
