## `sources/binutils-gdb/gdb/testsuite/gdb.server/fileio-packets.py`
Purpose: GDB Python-side helpers for remote `vFile:stat`/`vFile:lstat` tests against gdbserver. Important symbols: `hex_encode`, `unescape_remote_data`, `decode_stat_reply`, `remote_lstat`, `remote_stat`, `stat_result_to_dict`, `check_lstat`, `check_stat`; dependencies are `gdb.RemoteTargetConnection`, `os`, `stat`, and a shared filesystem view between GDB and gdbserver. Risks/study notes: `hex_encode` is ASCII-only, `decode_stat_reply` hard-codes the `F40;` prefix and 68-byte reply shape, defaults to big-endian, and indexes `buf[0]` without a pre-length guard, so it is deliberately test-focused rather than defensive.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/inferior-args.c`
Purpose: minimal inferior that prints each argv entry as `[%d] %s`. Important symbol is `main`; dependency is `stdio.h`. Integration role: checks argument propagation/quoting through gdbserver launch paths. Risk is low; test sensitivity is mainly exact stdout formatting and argv ordering.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/multi-ui-errors.c`
Purpose: long-lived inferior used while testing multi-UI/server error handling. Important symbols: global `server_pid`, `main`, startup marker string `@@XX@@ Inferior Starting @@XX@@`; dependencies are `unistd.h` and `sys/types.h` for `getppid`/`pid_t`. Integration role: exposes gdbserver PID and keeps the process alive for ~120 seconds; risk is timing dependence if harness assumes the startup print or sleep window.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/no-thread-db.c`
Purpose: tiny TLS-bearing inferior for tests that run without thread_db support. Important symbol is `__thread int foo`; `main` assigns it and returns it. Integration role: gives GDB a TLS access point plus a comment anchor `after tls assignment`; risk is toolchain/target dependence around TLS emission.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/normal.c`
Purpose: trivial “normal exit” server-side inferior. Only symbol is `main` returning 0. Integration role: baseline success case with essentially no behavioral surface; risk is negligible.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/pread-offset-size.S`
Purpose: assembly fixture to create a very large binary image (>2 GiB) for offset/size handling tests. Important symbols: `_start`, `f`, and `.skip 3742415472`; role is ABI/binary-tooling stress, not normal execution. Risk/study note: success depends on assembler/linker/object-format tolerance for sparse huge text ranges.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/reconnect-ctrl-c.c`
Purpose: long-sleeping inferior for reconnect and interrupt (`Ctrl-C`) scenarios. Important symbol: `main` looping `sleep(1)` 30 times; dependency `unistd.h`. Integration role: supplies a predictable interrupt window; risk is time-based flakiness if the harness is slow.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/remote-read-msgs.c`
Purpose: no-op inferior for tests that focus on remote protocol messaging rather than inferior behavior. Only symbol is `main` returning 0. Integration role: isolates transport logic from program logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/server-kill.c`
Purpose: exposes gdbserver parent PID to the test and then exits cleanly. Important symbols: global `server_pid`, local `i`, `main`, `getppid`. Integration role: lets the harness inspect/kill the server side via the inferior’s data; risk is dependence on parent/child relationship assumptions.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/server.c`
Purpose: minimal server inferior. Only symbol is `main(int argc, char **argv)` returning 0. Integration role: generic launch/connect smoke fixture.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/solib-list-lib.c`
Purpose: shared-library half of a solib enumeration test. Important symbols: static `libvar`, exported `libfunc`, and `raise(SIGUSR1)`; dependency `signal.h`. Integration role: forces a signal inside a DSO and returns data from library scope. Risk: behavior depends on signal handling policy in the harness.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/solib-list-main.c`
Purpose: main executable half of the solib listing test. Important symbol: external `libfunc`; `main` calls it and exits. Integration role: loads/calls the test DSO so GDB/gdbserver can enumerate it.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/stop-reply-no-thread-multi.c`
Purpose: multithreaded stop-reply fixture where thread IDs matter. Important symbols: `worker_blocked`, `main_blocked`, `unlock_worker`, `unlock_main`, `breakpt`, worker thread, `alarm(99)`; dependencies `pthread`, `unistd`, `stdlib`. Integration role: deterministic handshake so a worker hits `breakpt` only after the main thread has observed startup. Risk: spin loops rely on volatile polling and scheduler fairness.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/stop-reply-no-thread.c`
Purpose: simplest inferior for stop replies lacking thread info. Only symbol is `main` returning 0. Integration role: single-thread baseline for remote stop packet interpretation.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/sysroot.c`
Purpose: sysroot-related fixture with visible stdout. Important symbol: `main` printing `Hello World!`; dependency `stdio.h`. Integration role: combines executable lookup with an easy runtime sanity check.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/target-exec-file.c`
Purpose: minimal inferior for target exec-file handling. Only symbol is `main` returning 0. Integration role: separates exec-file metadata/path logic from program behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/twice-connect.c`
Purpose: no-op inferior for repeated connect/disconnect tests. Only symbol is `main(void)` returning 0. Integration role: stable target across two attach/connect phases.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/wrapper.c`
Purpose: wrapper-launch test fixture that exposes environment capture and a breakpoint anchor. Important symbols: static `d`, `marker`, `main` reading `getenv("TEST")`; dependency `stdlib.h`. Integration role: lets GDB inspect wrapper-set environment at `marker`; risk is dependence on the `TEST` environment variable being set as intended.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/access-mem-running-thread-exit.c`
Purpose: stresses memory access while threads rapidly exit and the leader calls `pthread_exit`. Important symbols: `global_var`, `create_thread`, heap-owned `struct thread_arg`, recursive `thread_fn`, `setup_done`; dependencies are `pthread`, `assert`, `malloc`, `strerror`. Integration role: creates many transient threads plus parent-join chains to enlarge races around thread death. Risk: intentionally racy/high-churn test; leaks the final transferred `thread_arg` by design.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/async.c`
Purpose: async/non-stop thread test with two worker loops. Important symbols: `NUM`, `threads_started_barrier`, `thread_function`, `all_started`; dependencies `pthread`, `usleep`, `sleep`. Integration role: all threads synchronize before endless looping so GDB can interrupt/inspect them consistently. Risk: no error checking on `pthread_create`.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-into-signal.c`
Purpose: attach while a thread is inside signal handling. Important symbols: `action`, `func`, `raise(SIGALRM)`, optional `USE_THREADS`; dependencies `sigaction`, `pthread` when enabled. Integration role: intentionally re-raises `SIGALRM` and aborts if control escapes the expected signal path. Risk: signal semantics are platform-sensitive; handler uses `SA_RESTART` but no `SA_SIGINFO` despite three-arg form.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-many-short-lived-threads.c`
Purpose: attach/detach stress with both joinable and detached short-lived threads. Important symbols: `n_threads`, `dthrds_create_mutex`, `joinable_fn`, `detached_fn`, `again`, `SECONDS`; dependency-heavy on `pthread`, `strerror`, `atoi`. Integration role: exercises runtime bookkeeping under constant thread churn and repeated reattach windows. Risks: Linux/glibc-specific `pthread_setname_np`, timeout-driven behavior, and deliberate busy control via globals.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-non-stop.c`
Purpose: attach in non-stop mode to a thread-rich process. Important symbols: `n_threads`, `thread_func`, `alarm(30)`. Integration role: spawns 10 forever-sleeping threads and then loops forever in main, giving GDB stable attach targets. Risk is low beyond timing.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-slow-waitpid.c`
Purpose: attach fixture for slow thread-stop/waitpid behavior. Important symbols: global spin flag `go`, `perform_work`, `function`, `NUM_THREADS`; dependencies `pthread`, `assert`, `stdio`. Integration role: multiple threads plus main spin on shared state, maximizing simultaneous stop events. Risk: crude non-atomic spin intentionally relies on debugger interference rather than program-side completion.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/attach-stopped.c`
Purpose: attach to an already externally stopped program, optionally threaded. Important symbols: `func` with very long sleeps, `USE_THREADS` conditional. Integration role: gives a process that remains idle long enough to be manually signaled/stopped. Risk: depends on external signal orchestration.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/bp_in_thread.c`
Purpose: breakpoint-in-thread fixture with one permanently blocked worker and an active main loop. Important symbols: `cond_wait`, `noreturn`, `forever_pthread`, `break_me`; dependencies `pthread`, `nanosleep`. Integration role: one thread stays parked in `pthread_cond_wait` while main repeatedly hits a breakpoint anchor. Risk: no joins/cleanup because the process is intentionally endless.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/break-while-running.c`
Purpose: tests breakpoints inserted while threads are already running. Important symbols: `barrier`, `second_child`, `breakpoint_function`, two child loops, `wait_threads`; dependency `pthread_barrier_t`. Integration role: two workers call the same breakpoint site conditionally, allowing GDB to choose which thread trips based on `second_child`. Risk: infinite loops rely on debugger termination.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/check-libthread-db.c`
Purpose: validates per-thread `errno` and libthread_db awareness. Important symbols: `start_threads_barrier`, `break_here`, `thread_routine`, main-thread `errno=23`, worker `errno=42`; dependencies `pthread`, `errno`, `strerror`. Integration role: both threads set distinct TLS-backed `errno` values before the breakpoint region. Risk: worker loops forever, so progress depends on GDB intervention.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/clone-attach-detach.c`
Purpose: attach/detach test using raw `clone`-created thread-like entities. Important symbols: `STACK_SIZE`, global `clone_pid`, `clone_fn`, `CLONE_FLAGS`, `__clone2` on IA-64; dependencies `sched.h`, `wait`-style kernel threading semantics. Integration role: bypasses pthread abstractions and exposes low-level clone state to GDB. Risk: Linux/arch-specific behavior and manual stack allocation.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/clone-new-thread-event.c`
Purpose: verifies GDB preserves clone events even for unknown/non-`CLONE_THREAD` children. Important symbols: `tkill`, `local_gettid`, `fn`, raw `clone`, `waitpid(__WALL)`; dependencies Linux syscalls. Integration role: child immediately signals itself with `SIGUSR1`, producing a trace-stop-worthy event. Risk/study note: comments clarify this is deliberately “thread-like” in ptrace terms but actually a new thread group.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/clone-thread_db.c`
Purpose: tests thread_db interaction when a pthread creates a raw `clone` child. Important symbols: `clone_pid`, `thread_fn`, `clone_fn`, `waitpid(__WCLONE)`; dependencies `pthread` plus low-level `clone`. Integration role: mixes libpthread and raw clone code paths. Risk: Linux-specific and relies on precise clone/wait semantics.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/continue-pending-after-query.c`
Purpose: checks continuing with pending breakpoints/status after thread queries. Important symbols: static `global`, `break_function`, worker thread calling same breakpoint site as main. Integration role: two threads hit identical source location, useful for pending-event ordering. Risk is minimal.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/continue-pending-status.c`
Purpose: exercises continue when a breakpoint triggers after multiple threads exist and one non-event thread can be selected. Important symbols: `barrier`, `NUM_THREADS`, `thread_function` infinite loop breakpoint, `alarm(300)`. Integration role: barrier ensures both workers exist before the breakpoint is hit. Risk: deliberate endless looping.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/continue-some-running.c`
Purpose: partial-continue test where some threads remain running and later all exit together. Important symbols: `NUM_THREADS`, two barriers, `threads_started`, `gdb_watchdog(30)` from `gdb_watchdog.h`. Integration role: workers block at well-defined phases so GDB can resume subsets without losing joinability. Risk: external watchdog helper is required but not shown here.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/corethreads.c`
Purpose: produces a core from a secondary thread after asserting thread identity. Important symbols: globals `thread0`, `thread1`, worker `start` asserting `pthread_self()==thread1` then `abort()`. Integration role: GDB can inspect thread identities in a core. Risk: relies on `abort` as the intentional terminator.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/create-fail.c`
Purpose: provoke `pthread_create` failure after exhausting affinity variants, then wait for transient clone cleanup. Important symbols: `count_tasks`, arrays `attr`/`thr` sized by `CPU_SETSIZE`, `pthread_attr_setaffinity_np`; dependencies `/proc/<pid>/task`, GNU affinity APIs. Integration role: exercises failure-path thread events and solib timing around canceled newborn threads. Risks: Linux-specific `/proc`, affinity API dependence, and unusual expectation that failing `pthread_create` may still spawn/cancel a thread.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/current-lwp-dead.c`
Purpose: regression fixture for resuming after the currently selected LWP has exited. Important symbols: `do_clone`, `fn`, `fn_return`, `fn_exited`, `fn_return_reached`; raw `clone` without `CLONE_THREAD`. Integration role: selected/initial LWP dies before another clone reaches the breakpoint site. Risk: very ptrace-model-specific and Linux-only.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/del-pending-thread-bp-lib.c`
Purpose: tiny DSO supplying a symbol for pending thread breakpoint tests. Important symbols: global `global_var`, exported `foo(int)` writing it. Integration role: dynamic load/unload gives GDB a late-appearing function target. Risk is low.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/del-pending-thread-bp.c`
Purpose: coordinates a worker thread, breakpoints, and dynamic library load/unload to test deleting pending thread breakpoints. Important symbols: `barrier`, `barrier_wait`, `thread_worker`, `breakpt`, `dlopen(SHLIB_NAME)`, `dlsym("foo")`, `dlclose`; dependencies `pthread` and `dl*`. Integration role: three `breakpt` anchors bracket thread completion and DSO lifetime. Risk: depends on build-time `SHLIB_NAME` macro and lazy binding behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/detach-step-over.c`
Purpose: regression fixture for detaching while another thread is in displaced-step fixup territory. Important symbols: `n_threads`, `mypid`, `thread_func` with repeated increments, `again`, `SECONDS`, `signal(SIGUSR1, SIG_IGN)`. Integration role: many hot threads continuously hit a breakpoint-friendly instruction sequence while the harness reattaches. Risk: timing-sensitive and intentionally infinite.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/dlopen-libpthread-lib.c`
Purpose: DSO loaded at runtime that itself uses pthreads. Important symbols: `tfunc` and exported `f(void (*notifyp)(void))` creating/joining one thread. Integration role: lets GDB observe late libpthread usage through a library boundary. Risk: `tfunc` lacks an explicit return, but test intent is just thread creation and callback notification.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/dlopen-libpthread.c`
Purpose: main executable for dynamic loading of the pthread-using DSO. Important symbols: volatile `filename`, `notify` clearing it at `notify-here`, `dlopen`, `dlsym("f")`. Integration role: filename is expected to be primed by the harness, then GDB can stop when the callback fires from inside the library. Risk: hard failure if `filename` is not initialized.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/execl.c`
Purpose: thread-control-across-`execl` test from a threaded image into a non-threaded image. Important symbols: barrier `threads_started_barrier`, `thread_function`, dynamic construction of `new_image = argv[0] + "1"`, `execl` breakpoint site. Integration role: starts two worker threads before replacing the process image. Risk: assumes sibling executable naming convention and leaks `new_image` by design.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/execl1.c`
Purpose: replacement image for `execl.c`, intentionally non-threaded. Only symbol is `main` returning 0. Integration role: lets GDB verify thread state reset after exec.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/foll-fork-other-thread.c`
Purpose: follow-fork regression where a non-current thread performs `fork`/`vfork` via `FORK_FUNC`. Important symbols: `stop_looping`, worker `gdb_forker_thread`, `sleep_a_bit`, main loop with `break here`; dependencies `pthread`, `waitpid`, `errno`. Integration role: main thread remains in a simple stepping loop while another thread forks and reaps. Risk: build-time macro `FORK_FUNC` changes semantics.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/fork-child-threads.c`
Purpose: child-after-fork thread creation regression. Important symbols: `start` asserts false, `fork`, child `pthread_create`/`pthread_join`, ending `assert(0)`. Integration role: any successful child thread activity is meant to be debugger-observed rather than logically consumed. Risk: intentionally abortive control flow.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/fork-plus-threads.c`
Purpose: repeated fork children each creating/joining many threads. Important symbols: `NFORKS`, `NTHREADS`, `fork_child`, parent wait loop with `alarm(180)`. Integration role: combines process creation and short-lived thread groups. Risk: scalable stress can expose scheduling/resource variance.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/fork-thread-pending.c`
Purpose: mix many threads plus one forking thread to test pending events around fork and child thread creation. Important symbols: `NUMTHREADS`, `done`, barrier, `thread_forker`, child `start` asserting false. Integration role: all threads synchronize before one forks, the child creates a thread, and the parent releases others. Risk: intentionally abnormal child path and long timeout.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/forking-threads-plus-breakpoint.c`
Purpose: stress step-over and fork handling with many concurrent forkers plus a breakpoint-hitting thread. Important symbols: `NTHREADS`, `NFORKS`, `zero` for conditional breakpoints, `thread_forks`, `thread_breakpoint`, `break_out`; dependencies `errno`/`waitpid`. Integration role: maximizes collisions between thread suspension for breakpoint stepping and fork events. Risk: highly timing-sensitive; note duplicated `pthread_barrier_t barrier` declaration in the source.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/gcore-stale-thread.c`
Purpose: creates a stale/non-leader thread situation for `gcore` testing after the main thread exits. Important symbols: `main_thread`, worker `start` joins leader then returns at `break-here`, main does `pthread_exit`. Integration role: core capture should cope with the leader gone. Risk: depends on runtime allowing join on exited leader thread.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/hand-call-in-threads.c`
Purpose: manual inferior function-call test while multiple threads are blocked. Important symbols: `thread_count`, mutex/condvar pair, `incr_thread_count`, `noreturn`, `hand_call`, `all_threads_running`. Integration role: spawns `NR_THREADS` parked threads and provides a clean breakpoint once all are live. Risk: thread synchronization is simple but adequate; no cleanup because the process is debugger-driven.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/hand-call-new-thread.c`
Purpose: tests hand calls that create new threads. Important symbols: `foo`, endless `thread_function`, `new_thread` creating `NTHREADS` worker loops. Integration role: debugger can call `new_thread()` inside the inferior to force thread announcements during an infcall. Risk: created threads never terminate.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/ia64-sigill.c`
Purpose: complex Linux/IA-64-oriented signal/tracing regression that stops GDB itself, coordinates two worker TIDs, and waits for both to trap. Important symbols: `timed_mutex_lock`, `thread1_tid`/`thread2_tid` plumbing, `/proc` parsers `proc_string`/`proc_ulong`, `state_wait`, `cleanup`, optional IA-64 inline asm label. Integration role: verifies signal/breakpoint handling under tracer stop/resume and thread-specific traced-stop states. Risks: Linux `/proc` dependency, kernel state-string dependence, manual tracer control, and heavy architecture-specific assumptions.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/inf-thr-count.c`
Purpose: tests inferior thread count transitions visible to GDB. Important symbols: `spin`, `stage`, `thread_func`, `breakpt`; worker sets `stage=1`, main sets `stage=2` after join. Integration role: GDB can observe counts before creation, after creation, and after exit. Risk: relies on GDB mutating `spin` to make progress.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/infcall-from-bp-cond-other-thread-event.c`
Purpose: breakpoint-condition infcall regression where one thread’s condition function deliberately releases another thread that may hit another breakpoint or segfault path. Important symbols: `condition_core_func`, `condition_true_func`, `condition_false_func`, `raise_signal`, `worker_func`, `stop_marker`; dependencies `pthread_mutex`, `sched_yield`, `sleep`. Integration role: forces complex event interleaving while evaluating a breakpoint condition. Risk: intentionally nondeterministic scheduling, mitigated only by yield/sleep.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/infcall-from-bp-cond-simple.c`
Purpose: smaller infcall-from-breakpoint-condition fixture with helper functions returning true/false, segfaulting, or containing nested breakpoints. Important symbols: `is_matching_tid`, `return_true`, `return_false`, `function_that_segfaults`, `function_with_breakpoint`, `worker_func`, `stop_marker`. Integration role: lets the test script evaluate different condition-side inferior calls against several threads. Risk: helpers intentionally crash or nest events.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/infcall-from-bp-cond-single.c`
Purpose: single-thread-focus version of breakpoint-condition infcall tests with controlled startup/finish of peer threads. Important symbols: semaphores `startup_semaphore`/`finish_semaphore`, mutex `mutex`, `return_true`, `return_false`, `stop_marker`. Integration role: thread 0 passes the conditional-breakpoint site only after all other threads are known to exist. Risk: semaphore sequencing is crucial; missing returns in `worker_func` are tolerated for test code.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/infcall-from-bp-cond-timeout.c`
Purpose: timeout/error-path infcall fixture where the condition function wakes another thread that segfaults. Important symbols: semaphores `thread_1_semaphore`/`thread_2_semaphore`, `condition_func`, `do_segfault`, `worker_func`. Integration role: forces a condition evaluation to overlap another thread’s fatal event. Risk: deliberately faulting code and multi-semaphore coordination.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/infcall-thread-announce.c`
Purpose: lets GDB call inferior functions that start/stop threads and verifies thread announcement bookkeeping. Important symbols: `MAX_THREADS`, `thread_descriptor`, `thread_function`, `start_thread`, `stop_thread`, `init_descriptor_array`, `breakpt`. Integration role: the debugger can invoke thread lifecycle operations inside the inferior between two breakpoints. Risk: state is array-based and simple; correctness depends on disciplined lock/cond use already present here.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/info-threads-cur-sal-2.c`
Purpose: auxiliary compilation unit providing the worker source line that `info threads`/`list` should report. Only symbol is `start`. Integration role: split-file setup lets GDB verify source/line mapping across thread frames.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/info-threads-cur-sal.c`
Purpose: main half of the current-SAL thread-info test. Important symbol: external `start`; main creates and joins one thread. Integration role: ensures a thread frame exists in the companion file. Risk is minimal.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/info-threads-options.c`
Purpose: exercises `info threads` options with threads stopped in different states. Important symbols: `NUM`, barrier, `stop_here`, `spin`, `work`; even IDs stop at a breakpoint, odd IDs spin. Integration role: main and a subset of workers provide heterogeneous thread states for listing. Risk: workers that spin never terminate; debugger controls the end.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/interrupt-while-step-over.c`
Purpose: interrupt during breakpoint step-over stress with many threads. Important symbols: `NUM_THREADS`, `threads_started_barrier`, `infinite_loop`, `all_started`; workers and main all spin on `dummy++` breakpoint site. Integration role: ensures lots of simultaneous step-over candidates before an interrupt. Risk: no `pthread_create` result checks and deliberately endless loops.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/interrupted-hand-call.c`
Purpose: manual inferior call interrupted by a signal delivered to another thread. Important symbols: `threads[]`, `sigabrt_received`, `hand_call_with_signal`, `sigabrt_handler`, thread-count synchronization helpers. Integration role: after all threads block, GDB can call `hand_call_with_signal()` and observe signal interaction. Risk: polling on `sigabrt_received` assumes signal delivery to the chosen thread eventually completes.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/kill.c`
Purpose: kill-command fixture with optional multithreaded startup. Important symbols: `USE_THREADS` conditional, `setup`, barrier-based worker loops, final `return 0` breakpoint. Integration role: compares killing single-threaded versus threaded inferiors. Risk: background threads never stop on their own in threaded mode.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/killed-outside.c`
Purpose: process killed externally while threads exist. Important symbols: global `pid`, barrier, `all_started`, worker `fun`, long sleeps. Integration role: exposes PID to the harness and keeps both main and worker alive long enough for outside termination. Risk: time-based only.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/killed.c`
Purpose: one thread kills the whole process with `SIGKILL`. Important symbols: global `pid`, `child_func` calling `kill(pid, SIGKILL)`, main infinite sleep. Integration role: exercises debugger response to abrupt whole-process death from inside a thread. Risk is intentional process termination.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/leader-exit-schedlock.c`
Purpose: leader-exit regression when scheduling lock is relevant and many workers remain. Important symbols: barrier `threads_started_barrier`, `NTHREADS`, worker `start` sleeping forever, main `return 0` breakpoint. Integration role: leader exits after ensuring all threads are running. Risk: relies on debugger handling surviving threads after leader exit.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/leader-exit.c`
Purpose: classic leader-exit test. Important symbols: `main_thread`, worker `start` joins leader then sleeps at `break-here`, main does `pthread_exit`. Integration role: validates debugger stability after the thread-group leader disappears. Risk: timing around join and post-leader sleep is deliberate.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/linux-dp.c`
Purpose: dining philosophers workload for broad LinuxThreads/NPTL thread inspection. Important symbols: mutex ordering comments, `stdout_mutex`, `random_mutex`, `fork_mutex`, `shared_printf`, `shared_random`, `philosopher`; dependencies `select`, `rand`, many pthread primitives. Integration role: rich, long-running concurrent behavior with visible per-thread output and predictable lock structure. Risks/study notes: intentionally infinite, uses global shared state heavily, and the last philosopher reverses fork order to avoid deadlock.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/local-watch-wrong-thread.c`
Purpose: local watchpoint regression ensuring GDB attributes changes to the correct thread. Important symbols: `args[2]`, `thread_function0_1` breakpoint wrapper, `thread_function1`, per-thread increment loops. Integration role: two threads mutate different array slots at similar cadence. Risk: results from `pthread_create` are ignored.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/main-thread-exit-during-detach.c`
Purpose: detach regression where the main thread can exit while another detached worker sits at a breakpoint. Important symbols: `dont_exit_just_yet`, `breakpt` spin site, detached `thread_worker`, `_exit(0)`. Integration role: GDB flips the shared flag to release either/both threads during detach. Risk: harness must manage `dont_exit_just_yet` correctly to avoid hanging.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/manythreads.c`
Purpose: mass thread creation/join stress test. Important symbols: `threads[256]`, optional smaller stack size via `PTHREAD_STACK_MIN`, outer loop 1000 times. Integration role: pounds thread bookkeeping with 256,000 total thread lifetimes. Risk: no error checking on creates/joins, so failures would surface indirectly.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/multi-create.c`
Purpose: nested parallel thread creation from multiple creator threads. Important symbols: `NUM_CREATE`, `NUM_THREAD`, `create_function`, dynamic stack-size doubling, breakpoint at `pthread_attr_init`. Integration role: stresses concurrent thread creation metadata and attribute handling. Risk: output-heavy and repetitive; intended for race exposure rather than graceful failure handling.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/multiple-step-overs.c`
Purpose: regression for simultaneous breakpoint step-overs in multiple threads. Important symbols: `args[2]`, barrier reuse, `callme`, `child_function_2`, `child_function_3`, `wait_threads`. Integration role: thread 2 and thread 3 each spin through different breakpoint sites while main provides a coordination breakpoint. Risk: reused barrier initialization requires the precise sequence shown here.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/multiple-successive-infcall.c`
Purpose: repeated inferior-function-call test across several worker threads. Important symbols: `THREADCOUNT`, `print_barrier`, `threads[]`, `thread_ids[]`, `get_value`, `fast_fib`, `thread_function`. Integration role: synchronized workers compute at a common marker so GDB can make successive calls while thread context is stable. Risk: `thread_function` lacks explicit return, but the test is primarily breakpoint/scheduling oriented.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/names.c`
Purpose: thread naming test. Important symbols: `thread_data { name, barrier }`, `pthread_setname_np` on main and workers, `all_threads_ready`. Integration role: all names are assigned before the first barrier release so GDB can inspect them reliably. Risk: GNU-specific naming API.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/next-bp-other-thread.c`
Purpose: `next` while another thread can hit a breakpoint. Important symbols: `global_zero` for conditional breakpoint use, barrier, child loop breakpoint, main `sleep(2)` wait-thread breakpoint. Integration role: main is step-controlled while worker loops independently. Risk: child never exits on its own.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/next-fork-exec-other-thread.c`
Purpose: `next` in one thread while another repeatedly forks and execs the same program. Important symbols: `argv0`, `MAX_LOOP_ITER`, `worker_a`, `worker_b`, `"self-call"` mode, `FORK_FUNC`. Integration role: heavy fork/exec noise in one thread should not break stepping in the other. Risk: macro-defined fork flavor and repeated `execvp` make this highly environment-sensitive.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/next-fork-other-thread.c`
Purpose: `next` in one thread while several others continuously fork. Important symbols: `N_FORKERS`, `forker`, `sleep_a_bit`, `FORK_FUNC`, main long `for` loop with two distinct step lines. Integration role: produces frequent child-exit events that may interrupt stepping. Risk: endless fork churn until alarm or debugger intervention.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/next-while-other-thread-longjmps.c`
Purpose: `next` stability while other threads do `setjmp`/`longjmp` or C++ exceptions. Important symbols: `NTHREADS`, `break_out`, `thread_longjmp`, `thread_try_catch`, sequence of `LINE` macros. Integration role: main steps over a straight-line block while background threads exercise unusual control transfers. Risk: mixed C/C++ constructs mean the file expects C++ compilation semantics despite `.c` extension.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/no-unwaited-for-left.c`
Purpose: verifies GDB leaves no unwaited thread events after selectively resuming exiting threads. Important symbols: `main_thread`, barrier, `thread_a` exiting at `break-here`, `thread_b` joining leader, main `pthread_exit` at `break-here-2`. Integration role: two phases cover worker exit and leader exit. Risk: depends on precise thread selection by the debugger.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exc-1.c`
Purpose: exec-from-non-leader scenarios, variant 1 with a single worker thread. Important symbols: `image`, `argv1`, `thread_execler`, special `"inf"` mode to re-exec forever. Integration role: worker `execl`s the same image, letting GDB observe thread-library teardown across exec. Risk: naming/argv convention and intentionally recursive exec behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exc-2.c`
Purpose: variant where the worker first joins the main thread before execing. Important symbols: `main_thread`, `thread_execler`, `pthread_exit` in main. Integration role: leader is gone before the exec attempt, stressing non-leader exec handling. Risk: join/exec ordering is intentionally narrow.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exc-3.c`
Purpose: variant with extra looping threads present when a non-leader exec occurs after leader exit. Important symbols: `THREADS`, `barrier`, `thread_execler`, `just_loop`, `loop_thread[]`. Integration role: adds concurrent noise while preserving a synchronized launch before exec. Risk: heavily timing-dependent and intentionally leaves background loops active until exec.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exc-4.c`
Purpose: exec-by-worker variant without leader exit but with multiple extra threads. Important symbols mirror variant 3 minus `main_thread`. Integration role: isolates “non-leader exec with peer threads alive” from “leader already exited”. Risk is similar: synchronization and exec timing dominate.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/non-ldr-exit.c`
Purpose: non-leader thread calls `exit(0)` directly. Important symbols: worker `start` with `exit(0)` at `break-here`, main joins then aborts if control returns. Integration role: debugger can verify whole-process termination sourced from a worker thread. Risk is intentional abrupt exit.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/non-stop-fair-events.c`
Purpose: non-stop event fairness stress. Important symbols: `NUM_THREADS`, `signal_thread`, `got_sig`, `handler`, `INF_LOOP`, worker and main loops with `loop_broke`, timeout derived from `TIMEOUT`. Integration role: one thread repeatedly receives `SIGUSR1` while many others spin, exercising fair event delivery. Risks: global `signal_thread` must be set by the harness, and execution is highly timing-based.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/omp-par-scope.c`
Purpose: OpenMP lexical-scope visibility test across parallel, nested lexical, nested function, and nested parallel regions. Important symbols: locks `lock`/`lock2`, `omp_set_lock_in_order`, `single_scope`, `multi_scope`, optional `nested_func`, `nested_parallel`, `file_scope_var`; dependency `omp.h`. Integration role: carefully orders thread execution so GDB can inspect shared/private/firstprivate variables at reproducible points. Risk: OpenMP runtime/compiler support and GNU nested-function support are configuration-sensitive.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/omp-task.c`
Purpose: OpenMP task variable-scope test. Important symbols: recursive `foo(int n)`, task clause mix `shared/private/firstprivate`, local vars `share1/2/3`, `priv1/2`, `fpriv`. Integration role: lets GDB inspect task-frame data and recursive updates. Risk: task scheduling order is runtime-dependent, though correctness is not timing-critical here.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/pending-fork-event-detach-ns.c`
Purpose: non-stop detach regression with many fork-spamming threads and a touch-file completion signal. Important symbols: `NUM_FORKING_THREADS`, `barrier`, `should_exit`, `sigusr1_handler`, `forking_thread`, `break_here_first`, `TOUCH_FILE_PATH`. Integration role: after detach/release, workers exit and the program touches a file so the harness can confirm completion. Risk: Linux/process-heavy and depends on external signaling plus build-time path macros.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/pending-fork-event-detach-touch-file.c`
Purpose: helper binary that simply creates `TOUCH_FILE_PATH`. Important symbol: `main`; dependency `stdio.h`. Integration role: used by other fork tests when only an exec-safe side effect is allowed. Risk: no error checking on `fclose`.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/pending-fork-event-detach.c`
Purpose: pending-fork-event detach test configurable for main-thread or other-thread forking. Important symbols: `release_forking_thread`, `break_here`, `do_fork`, `thread_func`, macros `FORK_FUNCTION`, `TOUCH_FILE_BIN`, `MAIN_THREAD_FORKS`/`OTHER_THREAD_FORKS`. Integration role: one execution path hits a breakpoint while the other blocks until GDB releases it to fork/exec. Risk: behavior depends heavily on compile-time macro selection and possible `vfork` semantics.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/pending-step.c`
Purpose: scheduling-lock/pending-step fixture with one spawned thread plus main executing same loop body. Important symbols: `NUM`, global `args`, `thread_function` increment breakpoint. Integration role: both main and worker share the exact source site used for step control. Risk: no error checking and no natural termination except exit from main.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/print-threads.c`
Purpose: stdout-printing multithread fixture. Important symbols: global `slow`, `NUM`, worker `thread_function` with optional extra prints/sleeps. Integration role: useful for output-order and thread-state observation. Risk: stdout interleaving is intentional; no synchronization beyond joins.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/process-dies-while-detaching.c`
Purpose: stress GDB detaching from a highly threaded process that exits immediately. Important symbols: `start_threads_barrier`, `NTHREADS`, `globalvar`, `mypid`, `thread_function` doing `_exit(0)`, optional `MULTIPROCESS` parent wait wrapper. Integration role: many threads synchronize so exit hits while GDB may still be detaching thread-by-thread. Risk: intentional abrupt exit and multiprocess variation via macro.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/process-dies-while-handling-bp.c`
Purpose: process exits while many threads are repeatedly stepping over a breakpoint. Important symbols: `NTHREADS`, `barrier`, `zero` for conditional breakpointing, `thread_func`, short `usleep(100)` grace before return. Integration role: maximizes the chance GDB is mid-breakpoint handling when the process disappears. Risk: highly timing-sensitive.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/process-exit-status-is-leader-exit-status.c`
Purpose: verifies reported process exit status comes from the leader, not an arbitrary thread. Important symbols: `NUM_THREADS`, barrier, `do_exit` using raw `syscall(SYS_exit, exitcode)`, worker `start`. Integration role: all threads exit nearly simultaneously with distinct codes, leader using `1`. Risk: Linux syscall dependence and subtle group-exit semantics are the whole point.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/pthread_cond_wait.c`
Purpose: classic blocked-thread fixture using `pthread_cond_wait`. Important symbols: `cond_wait`, `noreturn`, `forever_pthread`, `break_me`. Integration role: one thread parks forever in a condvar wait while main repeatedly hits a breakpoint anchor. Risk is minimal and intentional endlessness.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/pthreads.c`
Purpose: long-running general pthreads demo/regression with main plus two worker threads repeatedly hitting `common_routine`. Important symbols: `verbose`, `common_routine`, `thread1`, `thread2`, `foo`, `print_error`; dependencies `pthread_attr_setscope`, sleeps, strerror. Integration role: broad legacy thread debugging surface with shared statics, function frames, and lots of repeated scheduling points. Risks: very long runtime loops and some unused state (`full_coverage`, `hits`) that exists mainly for debugger inspection.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/queue-signal.c`
Purpose: queued-signal handling test across multiple threads with pending signals. Important symbols: `ready`, per-signal atomic flags, thread-count condvar, `sigusr1_thread_function`, `sigusr2_thread_function`, `all_threads_running`, `all_threads_done`. Integration role: one worker self-sends `SIGUSR1`, another is meant to receive a debugger-injected `SIGUSR2`, and main receives `SIGABRT`. Risk: progression depends on GDB setting `ready` and injecting signals in the intended order.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/reconnect-signal.c`
Purpose: reconnect test where a specific middle thread receives a signal. Important symbols: `thread_2`, `unlocked`, `start2`, `start`, `handle`. Integration role: nested thread creation ensures the signaled thread is neither first nor last in a simple thread list. Risk: handshake is lightweight and depends on signal delivery timing.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/schedlock-new-thread.c`
Purpose: schedule-locking regression around newly created threads. Important symbols: compile-time `SCHEDLOCK`, `thread_func`, breakpoints at `pthread_create` and return 0. Integration role: same binary supports two expectations: with schedlock disabled the new thread may run; with it enabled main sleeps instead of joining. Risk: behavior is explicitly configuration-dependent.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/schedlock-thread-exit.c`
Purpose: schedule-locking regression around thread exit/join churn. Important symbols: `nthreads=10`, trivial `thread_func`, loops of create/join with asserts. Integration role: rapid thread turnover without extra work isolates debugger scheduling behavior. Risk is low.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/schedlock.c`
Purpose: core scheduling-lock test where main and worker run identical tight loops. Important symbols: `args`, `some_function`, `call_function`, `MAYBE_CALL_SOME_FUNCTION`, `thread_function`; dependency `usleep` to make step-over visible. Integration role: one-line loop body is used for `step`/`next` scheduler-locking scenarios. Risk: intentionally infinite and sensitive to compiler optimization, partially mitigated by `volatile`/function call path.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/siginfo-threads.c`
Purpose: validates per-thread `siginfo_t` contents for targeted signals while GDB is stopped/resumed. Important symbols parallel `ia64-sigill.c`: `handler`, per-thread TID/flag sets, `/proc` readers, `tgkill`, `cleanup`. Integration role: after freezing the tracer, the inferior targets both worker TIDs with `SIGUSR1` and `SIGUSR2` and then verifies each thread saw both exactly once. Risks: Linux-specific syscall and `/proc` dependencies, and substantial timing/tracer-state sensitivity.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/signal-command-handle-nopass.c`
Purpose: signal-command regression with `handle nopass` and a worker thread. Important symbols: barrier, empty `handler`, `thread_function_sync`. Integration role: barrier guarantees `pthread_create` has completed before breakpointing in the worker. Risk: worker loops forever.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/signal-command-multiple-signals-pending.c`
Purpose: tests multiple pending signals on different threads. Important symbols: global `barrier`, `got_sigusr1`, `got_sigusr2`, per-signal handlers, `all_threads_started`, `all_threads_signalled`, `end`. Integration role: two worker threads are signaled separately after both reach their wait loop. Risk: barrier is reinitialized per thread-creation iteration, which is deliberate but non-obvious.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/signal-delivered-right-thread.c`
Purpose: ensures a signal delivered with `pthread_kill` is attributed to the intended thread. Important symbols: barrier, empty `handler`, two identical worker loops, `pthread_kill(child_thread[0], SIGUSR1)`. Integration role: both threads are alive and equivalent except for target selection. Risk: workers never terminate without debugger interference.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/signal-sigtrap.c`
Purpose: SIGTRAP handling test during thread startup/breakpointing. Important symbols: barrier, `sigtrap_handler`, `thread_function_sync`. Integration role: makes sure startup is complete when a worker-side breakpoint or trap is considered. Risk is minimal.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/signal-while-stepping-over-bp-other-thread.c`
Purpose: regression for signal delivery while stepping over a breakpoint in another thread. Important symbols: `args[2]`, barrier, `handler` sleeping briefly, `callme`, two child loops, wait-thread breakpoints, `pthread_kill(child_thread_2, SIGUSR1)`. Integration role: thread 2 and thread 3 provide distinct breakpoint regions, then a signal is forced into thread 2. Risk: ordering is intentionally subtle and timing-driven.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/sigstep-threads.c`
Purpose: single-step-through-signal-handler test in a threaded process. Important symbols: `var`, `handler` with two step markers including recursive `tgkill`, `start`, `main-start`; dependencies raw `tgkill/gettid`. Integration role: both main and worker provoke `SIGUSR1`, letting GDB step inside the handler with concurrent thread context. Risk: Linux syscall dependence and deliberate recursive signal activity.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/sigthread.c`
Purpose: stress pending-signal bookkeeping among several threads signaling each other. Important symbols: `NSIGS`, `barrier`, empty `handler`, `main_thread`, `child_thread`, `child_thread_two`, loops of `pthread_kill`. Integration role: sustained cross-thread signal traffic tries to expose debugger pending-signal bugs. Risk: extremely signal-heavy and CPU-intensive by design.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/slow-waitpid.c`
Purpose: LD_PRELOAD interposer library that slows selected `waitpid`/`sigsuspend` behavior to emulate a sluggish kernel. Important symbols: cached wait-status struct, `should_skip_waitpid`, `real_waitpid`, `send_sigchld_thread`, overridden `waitpid`, `real_sigsuspend`, overridden `sigsuspend`; dependencies `dlsym(RTLD_NEXT)`, signals, detached pthreads. Integration role: ABI/tooling relevant because it alters libc call behavior seen by GDB rather than the inferior. Risks/study notes: Linux/glibc-centric, only caches one status, uses process-directed `SIGCHLD`, and is intentionally invasive.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/staticthreads.c`
Purpose: small static-thread/TLS/semaphore test. Important symbols: global `semaphore`, optional `__thread int tlsvar`, `thread_function`, `tlsvar-is-set` print site, reduced stack size. Integration role: gives GDB a simple thread plus optional TLS value in both main and worker. Risk: `HAVE_TLS` and semaphore availability are configuration-dependent.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-N-all-progress.c`
Purpose: regression for `next N` ensuring all threads continue to make progress. Important symbols: barrier, `thread_func`, breakpoint at `pthread_create`, then `pthread_barrier_wait` and `pthread_join`. Integration role: if GDB fails to resume the worker after part of `next 3`, the join hangs, so the program is a precise progress detector. Risk is minimal and intentional.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-bg-decr-pc-switch-thread.c`
Purpose: background-step regression around breakpoint PC fixup and thread switching. Important symbols: architecture-sized `NOP` macro, worker `thread_function` with breakpointed NOP, `alarm(300)`. Integration role: very small instruction window exposes incorrect PC decrement/fixup handling. Risk: architecture sensitivity is explicit in the `NOP` definition.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-exec-execd.c`
Purpose: replacement image for step-over-across-exec tests. Important symbols: global `a_variable_in_execd`, local `foo`, `main` returning the global. Integration role: lets GDB confirm symbol/state after exec lands in the new image. Risk is negligible.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-exec.c`
Purpose: step-over while either leader or other thread calls `execve` via a wrapper syscall helper. Important symbols: compile-time exclusivity check for `LEADER_DOES_EXEC` vs `OTHER_DOES_EXEC`, `argv0`, barrier, `do_the_exec`, `my_execve` from `my-syscalls.h`. Integration role: same source supports two scenarios, with the non-execing thread surviving long enough to test debugger handoff. Risk: behavior depends on compile-time macros and sibling `-execd` binary naming.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-lands-on-breakpoint.c`
Purpose: verifies a step-over can land on an immediately following breakpoint in another thread. Important symbols: barrier, global `counter`, worker sequence `nop`/`nop`/`usleep`, main infinite loop wait breakpoint. Integration role: one thread provides adjacent instruction breakpoints, the other ensures step-over does not finish first accidentally. Risk: inline asm assumes target accepts `nop` syntax.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-process-exit.c`
Purpose: process-exit during step-over, with either main or worker being the exiting thread depending on `other_thread_exits`. Important symbols: global `other_thread_exits`, worker `exit(0)` site, main `exit(0)` site, `alarm(30)`. Integration role: GDB toggles the flag to choose which exit path to study. Risk: intentionally abrupt termination.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-thread-exit-while-stop-all-threads.c`
Purpose: stress stopping all threads while others are rapidly exiting via raw `my_exit`. Important symbols: `NUM_THREADS`, `stepper_over_exit_thread`, `spawner_thread`, `break_here`, `breakpoint_hitter_thread`; dependency `../lib/my-syscalls.h`. Integration role: one thread constantly creates exiting threads while another constantly hits a breakpoint. Risk: very high event rate and no steady state by design.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-thread-exit.c`
Purpose: repeated thread-exit step-over regression. Important symbols: `thread_func` calling `my_exit(0)`, configurable `n_threads`, post-loop `sleep(3)`. Integration role: many short-lived threads ensure GDB sees thread-exit events before process exit. Risk: dependency on helper syscall wrapper and no useful behavior if it returns.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/step-over-trips-on-watchpoint.c`
Purpose: watchpoint-versus-step-over regression. Important symbols: `watch_me`, `other`, worker writes `watch_me = 1` at the breakpoint site, main infinite wait loop. Integration role: lets GDB test a watchpoint trigger arriving while stepping over another thread’s breakpoint. Risk: endless unless debugger intervenes.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/stepi-over-clone.c`
Purpose: `stepi` over thread creation, optionally including a third thread and an extra idle thread via environment. Important symbols: `start_third_thread`, `thread_worker_1`, `thread_worker_2`, `thread_idle_loop`, `MAKE_EXTRA_THREAD`. Integration role: debugger can toggle `start_third_thread` before stepping to create extra announcement complexity. Risk: long sleeps and environment-dependent topology.

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/stepi-random-signal.c`
Purpose: instruction-stepping with an asynchronously delivered ignored-by-default signal. Important symbols: `main_thread`, worker `start` sending `SIGCHLD` to main, two breakpoint sites. Integration role: random signal arrival should not derail `stepi`. Risk: relies on default `SIGCHLD` disposition and scheduler timing.


