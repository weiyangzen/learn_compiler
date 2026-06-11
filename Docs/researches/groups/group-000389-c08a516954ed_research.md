## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-rtti.cc`
Purpose-built C++ MI varobj test for RTTI-sensitive type rendering and updates. Key symbols are polymorphic `Base`/`Derived`, `First`/`MultipleDerived`, and the `use_rtti_*`, `type_update_when_use_rtti_test`, and `skip_type_update_when_not_use_rtti_test` functions whose `/*: ... :*/` blocks embed the actual MI/DejaGNU expectations (`set print object`, varobj creation, child listing, type-change checks). It depends on C++ RTTI, vtable emission via `virtual ~Base()`, and the testsuite harness that parses the inline directives. Main risk/study point is debugger handling of dynamic type vs static type across pointers, refs, nested fields, multiple inheritance layout, and null-to-derived transitions.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi2-amd64-entry-value.c`
Small optimized C testcase for AMD64 entry-value handling in MI. Important symbols are `different`, `validity`, and `invalid`, plus the `asm("breakhere_*:")` labels that create stable break locations after argument transformations and calls to `e`; `noinline,noclone` preserves call boundaries. Dependencies are plain C plus compiler support for GNU attributes and inline asm labels. Study focus is how parameter values survive optimization, when entry values are valid/invalid, and how call-site metadata should map back to user-visible arguments.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi2-amd64-entry-value.s`
Hand-kept/generated assembly companion to the previous C file, preserving optimized code plus DWARF and GNU call-site metadata. Important content is the emitted `DW_TAG_GNU_call_site`, `DW_AT_GNU_call_site_value`, `DW_OP_GNU_entry_value`, location lists like `.LLST5`, and symbolized break labels matching the C source. It depends on AMD64 codegen conventions and specific DWARF encodings, so it plays an ABI/debug-info regression role rather than business logic. Risk is brittleness: any compiler/codegen drift can invalidate exact line, register, or DWARF expectations.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi2-cli-display.c`
Minimal stepping/display target for MI-vs-CLI display interaction. `do_tests` increments `x` four times to provide multiple sequential source stops, and `main` calls it with a constant. No dependencies beyond standard C runtime. Study note: intentionally tiny so display/update behavior is isolated from control-flow noise.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/new-ui-bp-deleted.c`
Tiny program for breakpoint deletion behavior with the “new UI” MI tests. Only symbols are `foo` and `main`, with `main` storing `foo()` into `res` before returning. No dependencies. Integration role is to offer a stable callable symbol and return path for breakpoint lifecycle tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/new-ui-mi-sync.c`
Long-sleep target for MI synchronization tests involving a second UI. `main` just calls `sleep(180)`, so the inferior stays alive and idle. Depends on `<unistd.h>`. Risk/study: timing-based tests can be slow or flaky if harnesses do not interrupt promptly.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/non-stop-exit.c`
Multithreaded exit target for non-stop MI testing. Key pieces are `NTHREADS`, `thread_function` printing thread ids, and `main` creating/joining four pthreads. Depends on `pthread` and `stdio`; integration role is validating thread-exit notifications and overall process exit in non-stop mode. Risk is output interleaving, though the logic itself is straightforward.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/non-stop.c`
Core non-stop debugging workload with looping worker threads and a controllable early exit for thread 0. Important symbols are global `exit_first_thread`, empty marker `break_at_me`, `worker` with `sleep` retry logic to survive GDB’s hidden-thread-library breakpoints, and `create_thread`. Depends on `pthread`, `sleep`, `malloc`, and `perror/exit`. Study note: this is intentionally designed around debugger interference with syscalls and thread scheduling.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/ns-stale-regcache.c`
Busy-wait style inferior for stale-regcache scenarios in non-stop mode. `volatile int my_number` and the `while (my_number > 0) usleep(1);` loop keep a writable local alive for repeated inspection. Depends on `<unistd.h>`. Study note: volatility prevents optimization-away of the watched state.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/nsintrall.c`
Older non-stop interrupt-all testcase with multiple threads plus one thread executed on the main thread stack. Key symbols are global `args`, `NUM`, `thread_function`, and the direct `thread_function((void *)0)` call after `pthread_create` calls. Depends on pthreads and `usleep`. Risk/study: it intentionally mixes real threads and a synchronous call path, and it leaks/ignores errors because debugger event behavior, not app correctness, is under test.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/nsmoribund.c`
Thread-heavy non-stop testcase for moribund-thread and SIGTRAP handling edges. Globals `THREADS`, `args`, and volatile `done` coordinate worker loops; the breakpoint is on `(*myp)++;`, and a short `usleep(100)` after `done` attempts to expose bad trap handling. Depends on heap allocation and pthread join behavior. Risk is deliberate data-race style access to shared state, acceptable here because only debug-stop behavior matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/nsthrexec.c`
Tests exec-from-thread handling: a created thread calls `execl` on the current image path. Important symbols are global `image`, `thread_execler`, and `main` assigning `argv[0]` before spawning/joining. Depends on `execl`, `pthread`, and `abort`. Study note: once `execl` succeeds there is no normal return, so failure paths are explicit.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/pending.c`
Pending-breakpoint/shared-library MI target that exercises both static and dynamically loaded symbols. `pendfunc` is linked in normally, `pendfunc2` is found via `dlopen`/`dlsym`, and `marker()` provides stable probe points before and after load/use. Depends on `<dlfcn.h>` and on companion shared objects `pendshr1`/`pendshr2`. Risk/study: hard-coded `pendshr2.sl` name is platform/build-system sensitive.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/pendshr1.c`
Static/shared companion defining `pendfunc`, which immediately calls private `pendfunc1`. The body contains trivial locals to give debuggable instructions and symbols. No external dependencies. Integration role is providing a first-stage pending breakpoint resolution target.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/pendshr2.c`
Second shared-library companion exposing `pendfunc2` and `pendfunc3` as empty callable symbols. It exists purely so breakpoints can resolve after `dlopen`/`dlsym`. No dependencies. Study note: intentionally empty bodies keep symbol visibility without behavioral noise.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/pr11022.c`
Regression testcase for repeated hardware-watchpoint stops. Global `x` is assigned in a loop of 500 iterations, with comments marking a normal breakpoint and the expected watchpoint-triggering write. No dependencies. Risk/study: the repeated tight loop increases chances of exposing missed or duplicate watchpoint events.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/print-simple-values.cc`
C++ testcase for `PRINT_SIMPLE_VALUES` policy around scalars vs non-scalars and references/rvalue references. Key types are `struct s` and `union u`, and function `f` mixes plain ints, arrays, structs, unions, and references to each; `main` populates representative values including temporary array/aggregate arguments. Depends on C++ reference semantics. Study focus is argument classification: scalar refs should print simply, non-scalar refs should not.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/pthreads.c`
Generic pthread MI target copied from thread tests. Key symbols are `routine` with sleep-retry logic, marker `done_making_threads`, `create_thread`, and `main` creating five detached-by-logic threads before printing twice. Depends on `pthread`, `sleep`, and `stdio`. Integration role is stable multi-thread enumeration and stop behavior, not thread correctness.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/run-with-two-mi-uis.c`
Minimal long-running inferior for tests with two MI UIs attached. `main` just sleeps for `1234` seconds. Depends on `<unistd.h>`. Study note: no explicit return is fine in C but the point is merely to remain alive.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/solib-lib.c`
Shared-library side of a simple solib MI testcase. Exposes only `solibfunction`, with empty body. No dependencies. Integration role is symbol presence/load tracking.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/solib-main.c`
Main executable for the simple solib MI testcase. `main` calls external `solibfunction` and returns. Depends on linking against `solib-lib`. Study note: intentionally minimal so library-symbol visibility is the only variable.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/until.c`
Structured control-flow program for `until` command/MI tests. `foo` contains a small loop and several commented landmark lines (`in-loop`, `after-loop`, `until-here`, `until-there`), while `main` adds an `at-return` marker. No dependencies. Risk/study: line-sensitive tests become brittle if formatting changes.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/user-selected-context-sync.c`
Threaded synchronization testcase for user-selected thread/context updates. Uses `pthread_barrier_t barrier`, `child_sub_function` and a main-thread infinite toggle loop with explicit breakpoint comments on both thread and main paths; `alarm(20)` ensures eventual exit. Depends on pthread barriers and `alarm`. Study note: barriers guarantee both worker threads are live before entering the breakpoint loops.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/var-cmd.c`
Large omnibus MI varobj target covering locals, blocks, nested structs/unions, pointers, anonymous members, frozen varobjs, floating varobjs, bitfields, and nested type handling. Important symbols include `simpleton`, `weird_struct`, `_struct_n_pointer`, `anonymous`, `do_*_tests` functions, and many embedded `/*: ... :*/` test directives for varobj creation, update, freezing, type-change, and child enumeration. Depends only on libc and the testsuite parser that consumes inline MI commands. Major study areas are edge-case type layouts, anonymous-field exposure, frozen update semantics, and DWARF-frame-sensitive reevaluation of floating expressions.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/vla.c`
Variable-length-array testcase for MI/local-variable display. `func(int n)` declares `int vla[n]`, fills it, and returns at the marked `vla-filled` line; `main` calls `func(5)`. No dependencies. Study note: VLA debug info and frame layout are the real targets.

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/watch-nonstop.c`
Bare non-stop watchpoint target with global `global` and a long `sleep(60)`. Depends on `<unistd.h>`. Integration role is to keep an inferior alive while GDB manipulates watchpoints asynchronously.

## `sources/binutils-gdb/gdb/testsuite/gdb.modula2/max-depth.c`
C helper for Modula-2 max-print-depth/value rendering tests. Nested structs `S1`/`S2`/`S3` create a three-level aggregate, and `main` fills `str`, `a`, and `b` before the marked return. Depends on `memcpy`. Study point is debugger traversal depth through mixed string and nested-struct fields.

## `sources/binutils-gdb/gdb/testsuite/gdb.modula2/multidim.c`
Static 2D array initializer for Modula-2 multidimensional indexing tests. Global `a[10][20]` is filled sequentially before calling marker `here()`. No dependencies. Integration role is predictable rectangular-array contents for expression and printer checks.

## `sources/binutils-gdb/gdb/testsuite/gdb.modula2/unbounded1.c`
C model of a Modula-2 “unbounded” string/array descriptor: pointer plus high bound. `foo` checks `a._m2_contents[3]`, while `main` fills a 6-byte local array including NUL and passes a descriptor with `_m2_high = 4`. No dependencies. Study note: this intentionally separates allocated length from logical high bound.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/address-space-reset.c`
Multi-thread target for address-space reset scenarios. Worker thread clears `spin` then sleeps forever; `main` waits for that handoff, hits `breakpoint_1`, assigns `a = 42`, hits `breakpoint_2`, then would block on `pthread_join`. Depends on pthreads, `sleep`, and `alarm`. Risk/study: synchronization is intentionally crude but sufficient for debugger sequencing.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/attach-no-multi-process.c`
Attach target meant to be started outside GDB. `main` sets `alarm(10)` and spins in `usleep(1)` forever-ish. Depends on `<unistd.h>`. Integration role is validating attach behavior when multi-process support is unavailable or disabled.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/attach-while-running.c`
Simple attach-while-running target. Global `global_var = 123` gives inspectable state, and `main` sleeps for 30 seconds. Depends on `<unistd.h>`. Study note: the function omits an explicit return, but the point is only a live process.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/bkpt-multi-exec.c`
Exec-chain helper that rewrites its own executable path from `bkpt-multi-exec` to `crashme` and then `execl`s it. Important symbols are local `prog`, `len`, and the path surgery using `memcpy`. Depends on string/path libc calls and `PATH_MAX`. Risk/study: hard-coded suffix lengths make this filename-sensitive.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/bp-thread-specific.c`
Minimal thread-specific-breakpoint target despite having no threads itself; it just provides `foo` and `main`. No dependencies. Integration role is giving a stable symbol name and call site while multi-inferior/thread-specific logic is exercised elsewhere in the harness.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/crashme.c`
Intentional crash target used by exec/follow tests. `main` prints a line at a marked breakpoint and then dereferences `NULL` via `*foo`. Depends on `stdio`. Study note: deterministic crash after a pre-crash stop is the whole value here.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/detach-stepi.c`
Tiny stepping/detach testcase with two stack frames. `a_function` and `main` each create a local then return. No dependencies. Integration role is to make instruction-level stepping and detach state restoration easy to reason about.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/dummy-frame-restore.c`
Simple call graph used to test dummy-frame restoration. Static `f1`, `f2`, exported `commonfun`, and `main` calling `f1` then `f2` provide multiple symbol names with trivial bodies. No dependencies. Study note: the exported `commonfun` likely serves cross-binary symbol disambiguation in the tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/gdb-settings.c`
Trivial zero-return program for multi-inferior settings propagation tests. Only `main` exists. No dependencies. Integration role is just “a valid inferior”.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/goodbye.c`
Longer single-thread program with globals and several named functions, intended for multi-inferior symbol/function disambiguation. Key symbols are globals `gglob`, `glob`, mutators `mailand`, `goodbye`, `verylongfun`, arithmetic `foo`, and exported `commonfun`; `main` calls them in sequence without returning explicitly. No dependencies. Study point is abundant line coverage and a shared symbol name `commonfun` likely paired with another binary.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/hangout.c`
Attach/run target that prints argv then loops forever calling `hangout_loop` and `usleep(20)`. `alarm(30)` prevents permanent orphaning. Depends on `stdio` and `unistd`. Integration role is a persistent process with a callable loop symbol.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/hello.c`
Companion long-lived inferior with globals `hglob`/`glob`, routines `bar`, `hello`, `commonfun`, and a `hello_loop` spin. `main` mutates `glob`, calls shared-name helpers, then loops under `alarm(240)`. Depends on `exit`, `alarm`, `usleep`. Study note: like `goodbye.c`, symbol overlap seems intentional for multi-inferior disambiguation.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/inferior-specific-bp-1.c`
Breakpoint-location density testcase with inline expansion. Global `volatile int global_var`, inline `foo`, non-inline `bar`, and `stop_breakpt` give multiple potential stop locations, including “First location of bar.” Depends only on compiler inline support. Study focus is inferior-specific breakpoint resolution when one source line/function may expand into multiple code locations.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/inferior-specific-bp-2.c`
Second inferior-specific-breakpoint target, emphasizing multiple `bar` references and a call chain `main -> baz -> foo`, plus a second `bar` location in the static definition. No dependencies. Integration role is complementing the previous file with a different symbol graph and optimization profile.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/interrupt-bg-exec.c`
Background-execution interrupt target. Globals `wait_for_gdb`, and no-op markers `breakpt`/`all_started`, let the harness release the process from a wait loop and then catch a deliberate breakpoint. Depends on `alarm` and `sleep`. Study note: this is explicitly timing/coordination oriented.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-arch-exec.c`
Threaded exec testcase for architecture-switch/follow-exec behavior. It rewrites `argv[0]` from `multi-arch-exec` to `multi-arch-exec-hello`, uses a `pthread_barrier_t` to ensure both main and worker are resumed before `execl`, and loops in the worker. Depends on pthreads, path/string libc, and `execl`. Risk is filename-length sensitivity and synchronization brittleness, though the barriers are there to minimize ptrace races.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-attach.c`
Process-plus-thread attach target that runs for about 120 seconds in both main and worker thread. `thread_func` and `main` both sleep in loops before a final join. Depends on pthreads and `sleep`. Integration role is long-lived attachability with more than one thread.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-core-files-1.c`
Crash/corefile target with nested calls `main -> baz -> bar -> abort`. Depends on `<stdlib.h>`. Study note: the extra frame depth helps distinguish this core from the companion variant.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-core-files-2.c`
Simpler crash/corefile target where `main` calls `foo`, which aborts. Depends on `<stdlib.h>`. Integration role is a second distinguishable core producer.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-exit.c`
Minimal clean-exit inferior. `main` returns `0`. No dependencies. Used when only inferior exit bookkeeping matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-kill.c`
Kill-handling target with stored `pid`, marker `initialized`, `alarm(10)`, and a tight infinite loop. Depends on `getpid`. Study note: the busy loop avoids syscalls after initialization, making kill timing more deterministic.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-re-run-1.c`
Re-run testcase with globals `re_run_var_1` and thread-local `tls_var`, plus one worker synchronized by `pthread_barrier_t barrier`. Depends on pthreads and TLS support. Integration role is checking re-run state reset across ordinary globals, TLS, and thread creation.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-re-run-2.c`
Same structure as `multi-re-run-1.c` but with `re_run_var_2 = 2`. It exists to provide a second distinct inferior/binary for re-run comparison. Same dependencies and study concerns apply.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-remote-target.c`
Fork-based remote/multi-target testcase. Both parent and child call stable breakpoint target `breakpt()`, parent then `waitpid`s and asserts normal child exit. Depends on `fork`, `waitpid`, `assert`, and libc exit. Study note: symmetric parent/child breakpoint hits are the key behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-target-info-inferiors.py`
Python helper implementing `info connections`/`info inferiors` style output using the GDB Python API. Important symbols are `conn_num`, `make_target_connection_string`, `info_connections`, and `info_inferiors`, with careful column-width formatting and use of `gdb.connections()`, `selected_inferior()`, and `inferiors()`. Depends on the in-process `gdb` module. Integration role is validating API parity with GDB’s built-in reporting.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-target.c`
Primary multi-target live inferior with one helper thread and repeated function cycle in the main thread. Key symbols are `exit_thread`, `wait_for_gdb`, functions `function1`..`function5`, and `all_started`; comments mark breakpoints on `function1` and `function2`. Depends on pthread barriers and `sleep/alarm`. Study note: repeated loop plus named functions makes it easy to direct different inferiors/targets to different stops.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/multi-term-settings.c`
Attach target for terminal-setting preservation. `main` resets `SIGTTOU`, prints pid/count, calls `tcgetattr`/`tcsetattr` in a loop, and sleeps briefly; this intentionally triggers job-control behavior if backgrounded. Depends on termios, signals, and stdio. Risk/study: platform terminal semantics matter here more than program logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/pending-bp-del-inferior.c`
Tiny inferior for pending-breakpoint deletion tests. `main` returns `foo()`. No dependencies. Integration role is just a stable `foo` symbol and one call site.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/pending-bp-lib.c`
Shared library used by pending-breakpoint tests. Global `global_var` is mutated by exported `foo(int arg)`. No dependencies. Study note: mutation provides an observable side effect when breakpoint-triggered calls happen.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/pending-bp.c`
Dynamic-library pending-breakpoint target with explicit pre/post load and close markers. Important symbols are `breakpt`, volatile globals `global_counter` and `call_count`, `dlopen`/`dlsym`/`dlclose` workflow using `SHLIB_NAME`, and the counted loop calling `foo`. Depends on `dlfcn` and `abort`. Study point is breakpoint lifecycle as symbols appear, are called, and disappear.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/remote-with-running-inferior.c`
Remote target intended to stay active while GDB connects/manages inferiors. Global `global_var`, marker `breakpt`, and a 30-iteration loop of `sleep(1); breakpt();` give repeated deterministic stops. Depends on `<unistd.h>`. Integration role is testing remote operations while the inferior is already running.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/remove-inferiors.c`
Minimal program for remove-inferiors bookkeeping. Only `main` returning `0`. No dependencies. Pure harness placeholder.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/run-only-second-inf.c`
Another trivial zero-return inferior used when tests want activity only in a secondary inferior. No dependencies. Integration role is identity, not behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/start-inferior-specific-other.c`
Constructor-delayed long-running inferior. `ctor()` sleeps 2 seconds before `main`, and `main` then sleeps 60 to avoid premature exit notifications. Depends on constructor attributes and `sleep`. Study focus is inferior-specific startup sequencing before `main`.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/start-inferior-specific.c`
Similar to the previous file but with a 4-second constructor delay and immediate `main` return. Depends on constructor attributes and `sleep`. Integration role is providing different startup timing between inferiors.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/stop-all-on-exit.c`
Simple exit-after-delay inferior. Static `duration = 1` feeds `sleep(duration)` in `main`. Depends on `<unistd.h>`. Useful when tests need one inferior to exit and trigger “stop all” policy checks.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/tids-gid-reset.c`
Trivial zero-return program for thread/group-id reset tests. No dependencies. All semantics come from GDB-side bookkeeping, not program behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/tids.c`
Thread tree testcase with nested thread creation. `thread_function1` creates `child_thread[1]`, both worker functions loop forever sleeping, and `main` creates/join attempts under `alarm(300)`. Depends on pthreads. Study note: this creates parent/child thread relationships for TID/GID reporting tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/watchpoint-multi-exit.c`
Fork/wait target for watchpoint behavior around child exit. Globals `globalvar` and `expect_signaled` are debugger-controlled, `marker` and `child_function` are stable symbols, and parent validates child termination mode with `waitpid` macros before hitting `marker()`. Depends on fork/wait syscalls. Risk/study: exit-vs-signal expectations are externally injected, so correctness depends on harness setup.

## `sources/binutils-gdb/gdb/testsuite/gdb.multi/watchpoint-multi.c`
Threaded watchpoint target with three volatile globals `a`, `b`, `c`. Worker sets `b` and `c`, `marker_exit` sets `a`, and `main` asserts successful `pthread_create`/`join`. Depends on pthreads and `assert`. Integration role is checking watchpoints across worker-thread writes and final main-thread write.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/break-on-_exit.c`
Optimization-area testcase for stopping on `_exit`. `main` calls `_exit(0)` directly, then has unreachable `return 0`. Depends on `<unistd.h>`. Study note: bypasses normal libc exit handling and stack unwinding.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/clobbered-registers-O2-2.c`
Middle unit in a 3-file optimized-register test. `gen_movsd` calls external `start_sequence` and dereferences the returned pointer, encouraging register/value propagation across TU boundaries at `-O2`. No dependencies beyond the companion files. Study focus is debugger handling of clobbered or optimized-away register values.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/clobbered-registers-O2-3.c`
Companion TU defining `start_sequence` to return constant address `0xdeadbeef`. No dependencies. Integration role is to make the caller’s optimized behavior deterministic and slightly artificial.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/clobbered-registers-O2.c`
Driver TU for the clobbered-registers test. Volatile locals `x` and `y` are initialized then passed by address to `gen_movsd`. The volatility reduces over-optimization, while cross-TU calls preserve interesting register traffic. Risk/study: intentionally returns an invalid dereference result path if actually executed normally, but the debugger test likely intercepts earlier.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/empty-inline-cxx.cc`
C++ testcase for empty/small inline frame handling. `breakpt` is forced out-of-line with `ATTRIBUTE_NOCLONE`, `ptr::get_myclass()` is a single-line inline accessor, `intermediate` calls through it, and `MyClass::call()` hosts the final breakpoint. Depends on `attributes.h`, heap allocation, and C++ method inlining. Study note: line placement is carefully normalized to avoid DWARF pointing inconsistently at `{` vs body.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/empty-inline.c`
C analogue for empty/small inline handling. `test0` and `test1` contain `asm("")` anchors to preserve line table entries, and `main` calls them twice on separate lines before returning. Depends on `attributes.h` and GNU inline/asm behavior. Line sensitivity is the main risk.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-break.c`
Comprehensive inline-breakpoint stress test. It defines many static/non-static inline combinations (`func1`..`func8`, `inline_func*`, `func_inline_callee/caller`, `func_extern_caller`) and `main` drives each scenario with a `volatile int x` to prevent call folding. Dependencies are compiler support for `gnu_inline`/`always_inline`. Study focus is breakpoint placement, inline frame skipping, repeated inlined-call locations, and name-based breakpoint resolution when multiple inline bodies map to one PC.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-bt.c`
Backtrace-oriented inline test. Globals `x`, `y`, `z`, `result`, inline `func1/func2/return_one`, and out-of-line `not_inline_func` cooperate so `main` contains mixed inline and non-inline frames, including a deliberate inline call on a line that also has a non-statement line-table entry. Depends on `attributes.h`. Study note: comments explain GCC-version-specific tricks to prevent total optimization away of `return_one`.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-cmds.c`
Inline command/breakpoint behavior testcase. Inline functions `func1`, `func2`, `func3`, `outer_inline1`, `outer_inline2` are mixed with external helpers `bar`, `marker`, `noinline`, and `main` has several explicitly marked breakpoint lines. No local definitions for the helpers means this TU integrates with companion code. Study focus is how MI/CLI commands map breakpoints and stepping around inline call sites.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-entry.c`
Tests entry-point handling for inlined calls. `foo` is forced out-of-line, inline `bar` conditionally calls it, and `main` uses short-circuit boolean logic to reach `bar(2)` and maybe `bar(1)`. Depends on `attributes.h` and optimizer behavior. Study note: boolean-expression structure is intentional to create inline entry edges in generated code.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-locals.c`
Inline locals/stack-locals testcase. `func1` allocates a 64-int local array and publishes its address via global `array_p`, `func2` wraps it, and inline `scoped` creates nested lexical scopes with marked breakpoint lines. Depends on compiler inlining and external `bar()`. Risks/study: exposing an address to a local array is deliberate for debugger inspection but invalid outside the active frame.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-markers.c`
Companion helper definitions for inline tests. `bar` and `marker` are concrete breakpoint targets, `inlined_fn` is an always-inline helper, and `noinline` calls it from an out-of-line frame. Depends on extern globals `x`, `y`, `z`. Integration role is separating inline callee definitions from the main driver TU.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-small-func.c`
Small-header-inline testcase driver. `main` contains three commented source positions around a call to `callee()`. Depends on `inline-small-func.h`. Study note: almost all interesting behavior lives in the header’s inline definition and resulting line tables.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/inline-small-func.h`
Header-only inline callee with global definition `int counter = 42` and always-inline `callee()` setting it to zero. Depends on GNU inline attributes. Risk/study: defining a non-`static` global in a header is normally dangerous, but here it is likely included in exactly one TU.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/main.c`
Trivial zero-return program. No dependencies. Used when a plain optimized inferior is sufficient.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/solib-intra-step-lib.c`
Shared-library side of an intra-solib stepping testcase. `shlib_first` calls `shlib_second`, which aborts, and comments mark “retry”/“hit” lines for step behavior. Depends on `abort`. Study note: line comments are likely consumed by the harness, so edits are line-sensitive.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/solib-intra-step-main.c`
Main executable calling `shlib_first()` then returning. Depends on the companion library. Integration role is to transition from main executable into a shared library for step tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.opt/static-optimized-out.c`
Single `static int aaa;` TU used to test optimized-out/static-symbol handling. There is no `main`, so it is likely compiled into some larger scenario or inspected as an object. No dependencies. Study note: the lack of references invites optimization/symbol-elision behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/backtrace.c`
Performance workload for deep backtraces. `struct s` is large, `fun1` recurses until `BACKTRACE_DEPTH`, allocates another large local each frame, and calls `fun2` repeatedly at the bottom; `main` seeds the recursion. Depends on a build-time `BACKTRACE_DEPTH` macro. Study focus is stack depth and frame size, not algorithmic correctness.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/backtrace.py`
Perftest driver for repeated `bt` measurements. Class `BackTrace` warms up with two `bt`s, then runs `bt <depth>` 14 times per sample while varying dcache line size and inverse total size via GDB commands. Depends on `perftest.TestCaseWithBasicMeasurements` and the in-process `gdb` module. Integration role is measuring debugger cache sensitivity during backtraces.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/disassemble.py`
Perftest for disassembly speed. `Disassemble` warms up on `evaluate_subexp_do_call`, then repeatedly disassembles four large internal GDB functions while toggling code cache off/on between measurement groups. Depends on GDB Python API and perftest framework. Study note: function list is hard-coded to stress representative hot paths.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-hello.cc`
Tiny C++ data TU for “gmonster” symbol/type lookup tests. It defines a namespaced/global `std::string` symbol whose external name is macro-selected by `SHLIB` via `CONCAT2`. Depends on `<string>` and `gm-utils.h`. Integration role is providing a real `std::string` definition for expensive `ptype`/lookup tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-pervasive-typedef.cc`
Source half of a pervasive-typedef perf test. It defines `use_of_my_int`, `call_use_my_int_1`, and `call_use_my_int`, all routing through typedef `my_int` and static inline `use_my_int`. Depends on `gm-pervasive-typedef.h`. Study focus is debugger type printing where the typedef appears pervasively.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-pervasive-typedef.h`
Header defining pervasive typedef `my_int` and static helper `use_my_int`. No external dependencies. Integration role is intentionally simple source that can explode type-search costs in debug info.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-std.cc`
Mock-`std` support TU for gmonster performance tests. In namespace `gm_std`, it defines `ostream cerr`, `init()` binding it to `std::cerr`, and explicit template instantiations for `basic_ostream<char>` and operator `<<`. Depends on real `<iostream>` and `gm-std.h`. Study note: explicit instantiation centralizes heavy template definitions to shape symbol lookup costs.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-std.h`
Header declaring a tiny mock `gm_std::basic_ostream`, streaming operator, typedef `ostream`, extern template declarations, extern `cerr`, and `init()`. Depends on `<iostream>`. Integration role is to mimic enough of libstdc++ naming/template structure to stress symbol/type lookup without relying on system `std::cerr` internals.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-use-cerr.cc`
Another gmonster TU, macro-naming an exported function that writes `"Yikes!\n"` to `gm_std::cerr`. Depends on `gm-std.h` and `gm-utils.h`. Study note: the macro-based symbol naming allows multiple shared-library variants.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gm-utils.h`
Utility macro header with token concatenation and stringizing helpers. No runtime behavior. Used by gmonster sources to generate variant symbol names and strings.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-null-lookup.py`
Perf test for failed symbol lookup. `NullLookup` iterates over named binary variants, selects the file, runs to `main`, expands symtabs once, repeatedly flushes symbol cache, and measures `p symbol_not_found`. Depends on `perftest.utils` helpers. Study focus is negative-path symbol resolution cost.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-pervasive-typedef.py`
Perf driver for `ptype call_use_my_int_1` across gmonster variants. It repeatedly selects each variant binary and measures the type-print command five times. Depends on `perftest.utils`. Integration role is isolating typedef-heavy debug-info lookup performance.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-print-cerr.py`
Perf driver for printing `gm_std::cerr` with cold symbol caches. For each run it selects the file, runs to `main`, flushes symbol cache before each sample, and measures `print gm_std::cerr`. Depends on `perftest.utils`. Study note: unlike the `ptype hello` test, it intentionally avoids pre-expanding symtabs.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-ptype-string.py`
Perf driver measuring `ptype hello` when symtabs are fully expanded. It selects each variant, runs to `main`, calls `mt expand-symtabs`, then measures two `ptype hello` calls per sample with symbol cache flushes in between. Depends on `perftest.utils`. Study focus is cost of searching expanded symtabs before indexes.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-runto-main.py`
Perf driver for time-to-`main`. For each run variant it repeatedly selects the binary and measures `utils.runto_main()`. Depends on `perftest.utils`. Integration role is baseline startup/loading performance.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster-select-file.py`
Perf driver for file-selection cost. `_doit` clears the selected file with `file` then selects a new binary; `execute_test` measures that per variant. Depends on `perftest.utils`. Study note: captures symbol/index loading overhead independent of execution.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster1.cc`
Minimal C++ executable calling `gm_std::init()` and returning. Depends on `gm-std.h`. Serves as one gmonster binary variant.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/gmonster2.cc`
Second minimal gmonster executable identical in structure to `gmonster1.cc`. It exists to create multiple binary variants with similar semantics but distinct identities. Same dependencies.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/lib/perftest/__init__.py`
Package marker for the perftest framework. Only contains a module docstring. No logic or dependencies beyond Python packaging.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/lib/perftest/measure.py`
Core measurement framework. `Measure` coordinates GC suppression and multiple `Measurement` objects; concrete measurements record `perf_counter`, `process_time`, wall time, and `/proc/<pid>/status` `VmSize`. Depends on Python `gc`, `time`, `os`, and Linux `/proc` for memory numbers. Risk/study: `MeasurementVmSize` is Linux-specific and `index(key)` will raise if `/proc/.../status` format changes unexpectedly.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/lib/perftest/perftest.py`
Framework-level testcase abstractions. `TestCase` provides `warm_up`, `execute_test`, and `run`; `TestCaseWithBasicMeasurements` wires in four standard measurements via `SingleStatisticResultFactory`. Depends on sibling modules `reporter`, `testresult`, and `measure`. Integration role is the base API all perf scripts subclass.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/lib/perftest/reporter.py`
Plain-text reporting backend writing summary and raw logs to `perftest.sum` and `perftest.log`. Key class is `TextReporter`, whose `report` computes average/min/max over samples. Depends only on Python file I/O. Risk/study: `TextReporter.__init__` passes `Reporter(append)` into `super()`, which is odd but harmless because only the `.append` attribute is used; it is not idiomatic inheritance.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/lib/perftest/testresult.py`
Result accumulation classes. `SingleStatisticTestResult` stores lists keyed by measurement parameter and reports them via a reporter; `SingleStatisticResultFactory` manufactures those results. No external dependencies. Integration role is simple aggregation for repeated samples per test configuration.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/lib/perftest/utils.py`
Utility helpers wrapping GDB Python commands. Important functions are `safe_execute`, `select_file`, `runto`, `runto_main`, and `run_n_times`; `select_file`/`runto` explicitly disable confirmation. Depends on `gdb`. Study note: helpers intentionally ignore many GDB errors to keep perf loops running.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/single-step.c`
Instruction-stepping workload. Global `volatile int flag = 1` keeps `main` in a loop doing integer/FP work on locals `d` and `f`. No dependencies. Integration role is a stable body for repeated `stepi` measurements.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/single-step.py`
Perf driver for `stepi`. `SingleStep` warms up by stepping `self.step` instructions, then measures stepping `1x..4x` that amount. Depends on GDB Python API and perftest framework. Study note: measurement id is the number of instructions stepped.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/skip-command.cc`
C++ stepping/skip-command workload. `func()`, class `c`, and `call_me(int,c)` are invoked inside `while (flag)` so GDB can measure stepping behavior when skipping selected functions/constructors. Depends on C++ object construction and a volatile loop control. Integration role is to exercise step-over/skip on mixed free-function and temporary-object calls.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/skip-command.py`
Perf driver for source-level `step`. It warms up with 10 steps, then measures stepping `1x..4x` of `self.step`. Depends on the perftest framework and GDB Python API. Integration role parallels `single-step.py` but at command semantics rather than raw instruction stepping.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/skip-prologue.c`
Workload for prologue-analysis performance. Functions `f1` and `f2` differ in simplicity and argument complexity, with `f2` taking aggregate and FP arguments to generate more interesting prologues. No external dependencies. Study focus is debugger analysis cost when inserting breakpoints on functions needing prologue skipping.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/skip-prologue.py`
Perf driver repeatedly creating and deleting breakpoints on `f1` and `f2`. It flushes the code cache between measurement rounds by toggling `set code-cache`. Depends on GDB Python API. Study note: breakpoint creation itself is the measured operation because it triggers prologue analysis.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/solib.c`
Shared-library load/unload workload. `do_test_load` builds `solib-lib%d` names, `dlopen`s many handles into global `handles`, and `do_test_unload` closes them in forward or reverse order depending on `SOLIB_DLCLOSE_REVERSED_ORDER`; `main` just calls marker `end()`. Depends on `dlopen`/`dlsym` semantics or Windows shims. Risk/study: hard-coded library naming and platform-specific dlopen wrappers are central to the test.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/solib.py`
Perftest driver for solib load/unload handling. `SolibLoadUnload1` warms up with one load/unload pair, then repeatedly invokes inferior calls to `do_test_load`/`do_test_unload`, measuring one side while executing the other unmeasured; `SolibLoadUnload` runs both modes. Depends on GDB inferior-call support. Study note: `num = num / 2` yields floats in Python 3, which may format awkwardly or break `%d` expectations if not coerced elsewhere.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/template-breakpoints.cc`
C++ template-expansion workload for breakpoint setting. Recursive `FirstDimension`/`SecondDimension`/`ThirdDimension` templates instantiate many copies, with the breakpoint-sensitive line inside `ThirdDimension<...,0,VAL>::value()`. Depends on `EXPANSION_DEPTH` macro and `<iostream>`. Risk/study: line number stability is explicitly critical.

## `sources/binutils-gdb/gdb/testsuite/gdb.perf/template-breakpoints.py`
Perftest driver that repeatedly creates and deletes a breakpoint at `template-breakpoints.cc:38`. Warm-up does this twice; test increases breakpoint count from 1 to 9. Depends on GDB Python breakpoints. Integration role is measuring line-spec resolution cost in large template instantiation sets.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/amd64-py-framefilter-invalidarg.S`
Hand-patched assembly/DWARF testcase for Python frame-filter robustness against invalid argument locations. Key detail is the `argc` formal parameter’s `DW_AT_location` being replaced with `DW_OP_drop`, making it nonsensical, while the rest of the CU remains a normal `main(int,char**)`. Depends on AMD64 assembly and explicit DWARF editing. Study note: this is intentionally malformed debug info.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/compare-enum-type-a.c`
First TU in an enum-type-comparison Python test. It includes shared enum declaration, defines global `enum e e1`, and returns `e1 + func()`. Depends on companion header and `compare-enum-type-b.c`. Integration role is providing one CU’s copy of the same enum type.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/compare-enum-type-b.c`
Second TU for the enum-type comparison test. It defines global `enum e e2` and `func()` returning `e2`. Depends on the shared header. Study note: separate CUs with identical enum declarations are useful for type equality/comparison API tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/compare-enum-type.h`
Shared header declaring `enum e { zero, one }`. No dependencies. Integration role is ensuring both CUs nominally share the same type definition.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/flexible-array-member.c`
Flexible/zero-length-array testcase for Python type APIs. Defines `struct no_size`, `struct zero_size`, and `struct zero_size_only`, allocates extra trailing storage, fills several items, then hits `break_here()`. Depends on `malloc`. Study focus is debugger representation of C99 flexible members vs GNU zero-sized arrays, including degenerate “array only” structs.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/gdb_leak_detector.py`
Reusable Python leak-test base class for GDB Python API objects. It uses `tracemalloc`, file-based filters, `_do_test(clear)` snapshots, and `run()` logic that expects zero retained bytes when references are cleared and non-zero retained bytes when references are kept. Depends on `gdb`, `tracemalloc`, and filesystem paths. Study note: subclasses only need to implement `allocate`/`deallocate` by storing and clearing Python references.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/lib-types.cc`
C++ data-rich target for Python type/introspection tests. It defines various cv-qualified objects, typedef chains, references, inheritance (`subclass1`), enum `enum1`, and deeply anonymous nested unions/structs inside `struct A`. No dependencies beyond the C++ runtime. Integration role is supplying many distinct `gdb.Type` shapes in one inferior.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/libpy-autoloaded-pretty-printers-in-newobjfile-event.so-gdb.py`
Auto-loaded pretty-printer registration script for a shared library. It defines `MyClassTestLibPrinter`, `build_pretty_printer()`, and registers a `RegexpCollectionPrettyPrinter` on `gdb.current_objfile()`. Depends on `gdb.printing`. Study focus is whether pretty-printers are registered before `new_objfile` Python listeners run.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/lookup1.c`
First CU for Python symbol/type lookup tests. It defines `struct the_struct`, `enum the_enum`, `union the_union`, `typedef the_typedef`, globals of each, and `function()`. No `main`, so it is a linked companion object. Integration role is providing one namespace of identically named types/symbols.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/lookup2.c`
Second CU for lookup tests. It redeclares the same type names but with different fields/enumerators, defines corresponding globals, references external `function`, and supplies `main()`. This depends on `lookup1.c` at link time. Study point is API behavior when same-named tags/typedefs exist in different compilation units.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/pretty-print-call-by-hand.c`
Target for a pretty-printer that itself calls back into the inferior. `struct mytype { char *x; }`, recursive `rec`, function `f()` with deep recursion, and recursive `g(mt, depth)` create layered call stacks; `main` initializes `mt.x` and calls `g`. No dependencies. Study focus is safety/reentrancy of pretty-printer-triggered inferior calls and frame selection.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/pretty-print-call-by-hand.py`
Pretty-printer script for the previous target. `MytypePrinter.to_string()` calls `gdb.parse_and_eval("f()")` before formatting `mt.x`, and `ec_lookup_function` installs the printer for `struct mytype`, with helper toggles to enable/disable it. Depends on GDB Python pretty-printer hooks. Risk/study: deliberately re-enters evaluation while printing, which is exactly the edge case under test.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-arch-disasm-style.c`
Newer Python architecture/disassembly-style target. `global_var` is modified repeatedly in `main` and `worker_func` to ensure more than 10 instructions and a nontrivial disassembly stream. No external dependencies. Integration role is giving `gdb.Architecture`/disassembly-style Python tests something stable to inspect.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-arch.c`
Minimal architecture API target with only `main() { return 0; }`. No dependencies. Used when the Python test only needs a live inferior/objfile.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-as-string.c`
Enum-to-string Python API target. It defines `enum EnumType` plus two `used` statics: one valid enumerator and one invalid cast value `20`. No dependencies. Study focus is how Python-side value/string conversion handles in-range vs out-of-range enums.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-auto-load-chaining-f1.c`
Dummy function object file used in auto-load chaining. `f1()` returns `1`. No dependencies. Integration role is its object-specific auto-load script, not its code.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-auto-load-chaining-f1.o-gdb.py`
Auto-load script for the `f1.o` object. It prints tracing messages, derives the sibling `-f2.o` filename by regex substitution, reads `region_2` from the inferior, and executes `add-symbol-file` for the second object. Depends on `gdb`, `re`, and the main test having allocated executable regions. Risk/study: filename regex and symbol/address assumptions are fragile by design.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-auto-load-chaining-f2.c`
Second dummy object for auto-load chaining. `f2()` returns `2`. No dependencies. Exists so the first auto-load script can chain-load its symbols.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-auto-load-chaining-f2.o-gdb.py`
Second-stage auto-load script, only printing current objfile information. Depends on `gdb`. Integration role is proving that chained `add-symbol-file` also triggers its own auto-load script.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-auto-load-chaining.c`
Main runtime for auto-load chaining. Globals `region_1`/`region_2` hold executable `mmap` regions; `allocate_page()` allocates a page but lacks an explicit `return addr;`, and `main` stores two pages then hits `breakpt()`. Depends on `mmap`, `sysconf`, and the loader scripts. Risk/study: missing return statement is notable; the test likely relies on compiler behavior or unshown warnings settings.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-autoloaded-pretty-printers-in-newobjfile-event-lib.cc`
Shared-library class implementation for pretty-printer auto-load timing tests. `MyClassTestLib` stores `id` and returns it from `getId()`. Depends on its header. Integration role is supplying a class with a library-specific pretty-printer.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-autoloaded-pretty-printers-in-newobjfile-event-lib.h`
Header declaring class `MyClassTestLib` with ctor, `getId`, and private `id`. No extra dependencies. Used by both library and main test.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-autoloaded-pretty-printers-in-newobjfile-event-main.cc`
Main executable for the new-objfile pretty-printer timing test. Global `bool all_good = false` is updated from Python, and `main` constructs `MyClassTestLib test(1)` then returns at a marked inspection point. Depends on the library header and external Python event script. Study note: `all_good` is the C-visible assertion channel from Python to the harness.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-autoloaded-pretty-printers-in-newobjfile-event.py`
Python event listener checking pretty-printer registration timing. `new_objfile_handler` filters for the custom library basename, then verifies `objfile.pretty_printers` contains exactly one printer named `my_library`; success writes `all_good = 1` into the inferior. Depends on `gdb.events.new_objfile`. Study note: failure mode prints diagnostic printer counts/names.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-bad-printers.c`
Container-structure target for bad pretty-printer tests. It uses global `array[100]` to avoid malloc, provides `make_container` and `add_item`, and `main` creates one-item container `c` before the breakpoint. No dependencies. Integration role is providing a simple aggregate with iterable children.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-bad-printers.py`
Pretty-printer script intentionally violating the children-iterator protocol in two different ways. `BadChildrenContainerPrinter1` yields a bare string instead of `(name, value)`, and `BadChildrenContainerPrinter2` yields tuples with a non-string first element; both are registered for `^container$`. Depends on `gdb.printing`. Study focus is GDB’s error handling for misbehaving Python printers.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-block.c`
Lexical-block and `gdb.Block` API target. `block_func` nests scopes with shadowed `i`/`f` names and a marked inner return; `no_locals_func`, `few_locals_func`, and `many_locals_func` exist specifically for `Block.__repr__()` tests. No dependencies. Study note: shadowing is deliberate to test block-local symbol lookup.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-bp-locations.c`
Overload-resolution target for Python breakpoint-location APIs. It defines both `short add(short,short)` and `int add(int,int)`, then calls each in `main`. Depends on C++ overloads despite `.c` extension in the prompt text; the syntax implies C++ compilation. Study focus is multiple locations for one spec.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-breakpoint-create-fail.c`
Simple target with `foo(int)` and `main` returning `foo(2)`. No dependencies. The real test is in Python creating an invalid watchpoint/breakpoint specification.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-breakpoint-create-fail.py`
Python script verifying failed breakpoint construction is safe. `MyBP` subclasses `gdb.Breakpoint`, but the test tries `MyBP("does_not_exist", gdb.BP_WATCHPOINT)` and expects `RuntimeError`; `stop()` would print if wrongly invoked. Depends on GDB Python breakpoint API. Study note: this catches misbehavior where partial breakpoint objects might survive failed creation.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-breakpoint.c`
Rich breakpoint API target in C++. Key symbols include namespace-scoped `foo_ns::multiply`, global `multiply`, `add`, throwing `do_throw`, and probe-enabled loop in `main` that repeatedly calls multiply/add and optionally emits `DTRACE_PROBE1`. Depends optionally on `sys/sdt.h` under `USE_PROBES`. Study focus is breakpoints on overloaded/namespaced functions, exception paths, and probe integration.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-caller-is.c`
Tiny call-chain target for caller-identification tests. `top_func -> middle_func -> bottom_func`, with a breakpoint comment at `bottom_func`. No dependencies. Integration role is obvious stack-shape simplicity.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-cmd-exception.c`
Minimal zero-return program for a Python command-exception test. No dependencies. All interesting behavior is in the auto-executed Python listener.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-cmd-exception.py`
Python listener registering for `new_objfile` and deliberately executing invalid command `print a` once. `MyListener` tracks `processed_objfile` to avoid repeats. Depends on `gdb.events.new_objfile`. Study focus is how GDB reports Python-triggered command exceptions during event callbacks.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-cmd-prompt.c`
Minimal inferior with a marked `break-here` return in `main`. No dependencies. Used while Python code issues nested commands that can affect prompting/connection state.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-cmd-prompt.py`
Python listener that, on first `new_objfile`, adds a second inferior, switches to it, tries `target remote <port>`, then switches back. Depends on `gdb.execute` and GDB inferior management. Risk/study: `self.port` defaults to `"uninitialized"`, so the harness must patch it before use.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-cmd.c`
Very small target declaring `struct foo { int ij; int bc; }` and a local `bar` in `main`. No dependencies. Integration role is to provide a simple typed local for Python command tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-color-leak.py`
Leak test for the `gdb.Color` Python API object. It disables bytecode generation, subclasses `gdb_leak_detector`, allocates `gdb.Color("red")`, and deallocates by clearing the Python reference. Depends on `gdb_leak_detector.py` and `gdb.Color`. Study note: success condition is printed `"PASS"` by the base detector.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-color-pagination.py`
Custom Python commands stress-testing colored/styled output and pagination. Defines `color-fill`, `style-fill`, `style-fill-v2`, `empty-lines`, and `full-lines`, using `gdb.Color`, `gdb.Style`, `gdb.write`, and raw `print`. Depends on the GDB Python styling APIs. Study focus is terminal pagination/state reset under large styled output bursts.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-commands-breakpoint.c`
Tiny target with static `test()` called three times from `main`. No dependencies. Designed so a Python breakpoint with custom command chaining can fire multiple times.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-commands-breakpoint.py`
Python breakpoint subclass that prepends Python callbacks into the `commands` string automatically. `PyCommandsBreakpoint` tracks instances by number and rewrites `commands` to run `run_py_commands`; `TestBreakpoint` updates an internal `var`, auto-continues, and disables extra commands after the third stop. Depends on GDB Python breakpoint semantics. Study note: overriding `__setattr__` for `commands` is the core trick.


