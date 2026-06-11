## `sources/binutils-gdb/gdb/testsuite/gdb.base/restore.c`
Purpose: stress GDB’s `return` command and saved-register recovery across nested stack frames. Important symbols are `increment`, generated `callee0..5`, `caller1..5`, and `driver`; the `register` locals plus “prologue” comments create predictable frames/register use, with only `stdio.h` as a dependency. Risk/study note: behavior is compiler-sensitive because `register` and frame layout are optimization-dependent, and the generated block is meant to stay mechanically regenerated.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/return-3.c`
Purpose: exercise `return` handling when a non-inlined function (`foo`) contains an always-inlined helper (`bar`). Key state is static global `c`; `foo` increments it once via inline code and once directly, then `main` prints the result using `stdio.h`. Risk/study note: this is mainly about inline-frame/debug-info interactions, so attribute honoring by the compiler matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/return-nodebug.c`
Purpose: caller side of a no-debug return-value test parameterized by `TYPE_NOSPACE*` macros. It declares external `TYPE func(void)`, stores the result in global `t`, calls empty `marker()`, and returns; integration depends on build-time macro substitution and the companion definition file. Risk/study note: type spelling is intentionally macro-driven to cover ABI return conventions for unusual scalar types.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/return-nodebug1.c`
Purpose: callee side of the no-debug return-value test. It defines `func()` returning literal `31` as macro-selected `TYPE`, pairing with `return-nodebug.c` to check whether GDB can reason about return values without debug info in one half. Risk/study note: coverage comes from compiling this file under multiple macro configurations.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/return.c`
Purpose: minimal `return` command fixture covering `void`, `int`, and `double` returns. `func1`, `func2`, `func3`, globals `tmp2/tmp3`, and printed milestones give stable stop points; dependency is just `stdio.h`. Risk/study note: simple structure makes it useful for checking GDB-side value injection rather than program logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/return2.c`
Purpose: broad return-value ABI test across scalar integer/floating types and `void`. Important symbols are the per-type globals (`*_returnval`), functions (`*_func`), and union `testval`, whose `ffff` buffer is prefilled to detect truncation/partial-register issues; the float/double cases use explicit non-NaN values to avoid misleading comparisons. Risk/study note: this is strongly ABI-dependent and specifically designed to expose wrong-sized or partially restored returns.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/retval-large-struct.c`
Purpose: verify returning a large aggregate by value. `struct big_struct_t`, global initializer `big_struct`, and `return_large_struct()` exercise struct-return ABI paths, with `main` assigning into local `test_struct`. Risk/study note: useful for architectures that return large structs indirectly via hidden pointers.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/rtld-step-main.c`
Purpose: trivial executable for runtime-loader stepping tests. Only `main()` exists and returns `0`, so integration role is to give GDB a minimal user program after loader handoff. Risk/study note: all interesting behavior is in startup/loader state, not source logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/rtld-step-nodebugsym.c`
Purpose: runtime-loader stepping case with a libc call present. `main` prints `"hello world"` via `printf`, which ensures symbol resolution through shared libraries while remaining tiny. Risk/study note: useful for distinguishing loader stepping from user-symbol/debug-symbol availability.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/rtld-step-rtld.c`
Purpose: custom entry-point test for stepping in an rtld-like binary. `_start()` calls `main()` directly then `_exit(0)`, bypassing normal CRT startup; `foo`, `bar`, and `baz` create a short call graph, and `unistd.h` provides `_exit`. Risk/study note: ABI/startup assumptions are intentional, so portability is limited and FreeBSD caveats are documented inline.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/run-after-attach.c`
Purpose: simple long-running inferior for attach/run sequencing tests. `main` just `sleep(600)` then returns, depending on `unistd.h`. Study note: long sleep gives GDB a stable attach window with no extra program noise.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/run-attach-while-running.c`
Purpose: attach-while-running fixture that optionally uses threads. Build requires `WITH_THREADS`; with threads enabled it uses `pthread_barrier_t`, `pthread_create`, and `assert` to synchronize a worker and the main thread before both sleep loops, with `all_started()` as a stop marker. Risk/study note: behavior differs materially with `WITH_THREADS`, so tests depend on compile-time configuration.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/run-control-while-bg-execution.c`
Purpose: background-execution control test. `main` stores `getpid()` into static `mypid`, calls empty `after_getpid()`, and sleeps, giving GDB observable state during async run control; dependency is `unistd.h`. Risk/study note: there is no explicit `return`, so it relies on C’s implicit fallthrough from `main`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/run-fail-twice.c`
Purpose: inert program used to exercise repeated run-failure handling from GDB rather than program behavior. `main` ignores arguments and returns `0`. Study note: all value is in launcher/test harness behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/run.c`
Purpose: classic recursive factorial program for run/stack/backtrace tests. `main` optionally uses `FAKEARGV`, includes `unbuffer_output.c` to force immediate output, and `factorial` has a local `local_var` specifically for scope checks. Risk/study note: recursion and comment markers are the real probes; argument handling is secondary.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/save-bp.c`
Purpose: breakpoint-save/restore fixture with multiple hit contexts. `break_me()` is called once plainly, once for thread-specific use, five times in a loop for conditional breakpoints, and once for command-list tests; comments mark intended stop sites. Study note: the code is simple because GDB breakpoint metadata is the subject under test.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/savedregs.c`
Purpose: saved-register and signal/unwind test. `caller` and `callee` compute from many arguments to force register use, `thrower` triggers SIGSEGV or arch-specific SIGILL, `catcher` sets volatile `done`, and `main` installs handlers before faulting. Risk/study note: architecture-specific illegal-instruction encoding and signal delivery make portability uneven by design.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/scope-hw-watch-disable.c`
Purpose: tiny scope/watchpoint lifetime fixture. `main` mutates locals `a` and `b` through a few assignments, giving GDB line/scope transitions with no control-flow noise. Study note: useful for checking automatic disabling of scope-limited hardware watchpoints.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/scope0.c`
Purpose: large scope-and-storage-class test covering file statics, function statics, many locals, and nested block scopes. Key pieces are globals `filelocal*`, `autovars()` with 100 locals to resist optimization, `localscopes()` with shadowed `localval` variables and `marker1..4`, plus `usestatics()`/`useit*()` to keep symbols emitted; integration depends on externs `init1` and `foo` from `scope1.c`. Risk/study note: much of the code exists solely to preserve debug-visible scope structure under aggressive optimization.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/scope1.c`
Purpose: companion translation unit for cross-file scope/static-symbol tests. It defines file statics, function-local statics inside `foo`/`bar`, `init1`, and `usestatics1()`/`useit1()` to keep otherwise-unused symbols alive; it integrates directly with `scope0.c`. Study note: this file mainly checks symbol lookup disambiguation across file scope vs function scope.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/segv.c`
Purpose: minimal SIGSEGV generator. `main` calls `raise(SIGSEGV)` and returns, depending only on `signal.h`. Study note: useful when the test only needs a predictable stop reason.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sep-proc.c`
Purpose: included implementation fragment for separate-source tests. It defines `say_hello()` printing via `printf` but notably does not include `stdio.h` itself, relying on inclusion context from `sep.c`. Risk/study note: that omission is intentional because the file is meant to be textually included.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sep.c`
Purpose: test source/debug handling when one `.c` file includes another `.c` file. It includes `sep-proc.c`, then `main` calls `say_hello()`, depending on `stdio.h`; integration role is specifically to emulate “separate” source constructs seen in other languages/toolchains. Risk/study note: textual inclusion can create unusual line tables and symbol ownership.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sepdebug.c`
Purpose: rich line/breakpoint-placement fixture. It mixes one-line functions (`marker1..4`), recursive `factorial`, multi-line conditionals, and many comment-marked breakpoint targets, with `stdio.h`/`stdlib.h` for runtime behavior. Study note: the source layout is more important than semantics; it targets edge cases in line table and breakpoint resolution.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sepdebug2.c`
Purpose: trivial companion binary for separate-debug-info cases. `main` returns `0`, making it a placeholder target for symbol/debug-file plumbing rather than runtime behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sepsymtab.c`
Purpose: minimal executable for separate-symtab handling. `main` immediately returns `0`; arguments exist only to give a normal `main` signature. Study note: useful when the test is about symbol-table loading/unloading, not code paths.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/server-del-break.c`
Purpose: bare executable used to test breakpoint deletion in remote/gdbserver scenarios. `main` returns `0`; all meaningful behavior is in debugger-side protocol handling.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/set-cwd.c`
Purpose: fixture for current-working-directory and environment inspection. `main` reads `HOME` via `getenv`, captures `getcwd` into static `dir[4096]`, and stops at the marked return; dependencies are `stdlib.h` and `unistd.h`. Study note: `home` is intentionally unused except to ensure environment access is present.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/set-inferior-tty.c`
Purpose: placeholder inferior for `set inferior-tty` tests. `main` simply returns `0`, so the test exercises GDB terminal redirection logic rather than program behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/setshow.c`
Purpose: small argv-printing program with stable line numbering. The leading comments guarantee line 1 contains no code, `main` bounds-checks `argc` and prints arguments via `printf`; dependency is `stdio.h`. Study note: source layout is intentionally part of the test contract.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/settings.c`
Purpose: minimal program with one global (`xxx1 = 123`) for settings/display tests. `main` returns `0`; the global provides an easy symbol/value target. Study note: debugger UI behavior matters more than runtime.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/setvar.c`
Purpose: type zoo for `set variable`/`whatis`-style tests. It defines many globals spanning scalars, arrays, pointers, structs, unions, enums, bitfields, function-returning types, and linked structures; `dummy()` touches them all and allocates/frees memory to keep symbols and `malloc` linked, while `main` just calls `dummy()`. Risk/study note: this file is intentionally dense and ABI-sensitive, especially around bitfields and function-pointer types.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/share-env-with-gdbserver.c`
Purpose: test environment sharing to gdbserver. `my_getenv` wraps `getenv`, `main` allocates a byte to keep `malloc` linked, reads `GDB_TEST_VAR`, prints success/failure, frees memory, and stops at a marked return. Study note: wrapper indirection exists specifically so GDB can call a non-optimized symbol.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/share-psymtabs-bt-2.c`
Purpose: second translation unit for partial-symbol-table backtrace tests. It defines `foo(int)` calling external `bar(int)`, integrating with `share-psymtabs-bt.c` to create a cross-file stack chain. Study note: intentionally tiny so psymtab loading behavior dominates.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/share-psymtabs-bt.c`
Purpose: main translation unit for partial-symbol-table backtrace tests. It defines `bar`, declares `foo`, and calls `foo(12345)` from `main`, forming a cross-TU call chain with `share-psymtabs-bt-2.c`. Study note: the value is in cross-file symbol loading/backtrace reconstruction.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shlib-unload-lib.c`
Purpose: shared-library side of unload tests. It includes `shlib-unload.h` and defines `foo`/`bar` that both return `inline_func()`, giving two exported functions whose bodies may inline away interesting code. Study note: the header’s always-inline helper is part of the test because GDB must cope with inlined code across library unload.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shlib-unload.c`
Purpose: main executable for unloading a shared library after resolving symbols. It conditionally abstracts `dlopen`/`dlsym`/`dlclose` for Windows vs POSIX, calls header `inline_func()`, loads `SHLIB_NAME`, invokes `foo` and `bar`, then closes the handle at a marked line. Risk/study note: platform loader API differences are handled here, but symbol/unload timing is the actual probe.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shlib-unload.h`
Purpose: shared header for unload tests. It defines always-inlined `inline_func()` returning `0` and declares exported `foo`/`bar`, so both executable and DSO share one inline definition. Study note: this arrangement helps test breakpoint/symbol behavior around inline code when the DSO vanishes.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shlib-unload.py`
Purpose: GDB Python helper that records breakpoint modification events. It imports `gdb`, maintains `bp_modified_counts`, defines `bp_modified(bp)` to count by breakpoint number, and connects it to `gdb.events.breakpoint_modified`. Study note: useful for verifying that unload-related breakpoint relinking produces the expected event stream.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shmain.c`
Purpose: main program for shared-library symbol and call tests. It includes `ss.h` and `unbuffer_output.c`, manipulates globals `g`, `eglob`, `s`, calls library functions `shr1`, `shr2`, `structarg`, `pstructarg`, and local helpers `local_structarg`/`mainshr1`; it also writes float global `sg`. Study note: cross-module data/function interactions are the key, especially struct-by-value/pointer calls.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shr1.c`
Purpose: shared-library companion providing globals and callable functions. It defines globals `sg`, `sgi`, static `sgs`, function `shr1` with nested-scope locals and a printed static address, plus `structarg`/`pstructarg`; depends on `ss.h` and `stdio.h`. Risk/study note: local shadowing and static/global mixtures are there to exercise symbol lookup in DSOs.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shr2.c`
Purpose: second simple shared-library source. It provides `shr2` and non-export-focused `shr2_local`, both doubling an integer; the `shr2-return` comment marks a stop site. Study note: small size isolates debugger behavior around a second DSO symbol.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shreloc.c`
Purpose: relocation/import test across shared-library boundaries. It uses `ATTRIBUTES` to mark imports on Windows/Cygwin, references external functions `fn_1`, `fn_2` and variables `extern_var_1`, `extern_var_2`, and calls/functions them from `main`. Study note: this is mainly about relocation and imported-symbol handling, not logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shreloc1.c`
Purpose: first exporting DSO object for relocation tests. It conditionally uses `__dllexport__`, defines static sink `static_var_1`, exported `fn_1(int)` that stores into it, and exported data `extern_var_1`. Study note: pairing with `shreloc.c` checks function and data relocations.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/shreloc2.c`
Purpose: second exporting DSO object mirroring `shreloc1.c`. It exports `fn_2(int)` and `extern_var_2`, with private `static_var_2` as side-effect storage. Study note: duplicated structure helps isolate per-object relocation resolution.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sigall.c`
Purpose: exhaustive signal-handling and signal-generation fixture. It defines no-op handlers for many possible signals, `gen_*` helpers that either `kill(getpid(), sig)` or call the handler when unavailable, and `main` unblocks signals, installs handlers conditionally, then raises them in sequence. Risk/study note: highly platform-dependent by design; preprocessor guards and duplicate-signal avoidance (`SIGPOLL` vs `SIGIO`, etc.) are central.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sigaltstack.c`
Purpose: nested signal-on-altstack test. `thrower` installs handlers and one-shot timers, `catcher` recursively moves through `MAIN -> OUTER -> INNER -> LEAF`, and `main` sets up `sigaltstack` with `SIGSTKSZ * NR_LEVELS` storage. Risk/study note: this specifically probes alternate-stack unwinding and nested timer signal delivery.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sigbpt.c`
Purpose: breakpoint/signal interaction test around a faulting memory access. `bowler()` reads address zero via volatile globals, `keeper()` is an installed SIGSEGV/SIGBUS handler, and `main` installs handlers then calls `bowler`. Study note: the convoluted zero-address read is intended to span multiple instructions for debugger stepping/breakpoint placement.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sigchld.c`
Purpose: verify that inferior startup does not leave `SIGCHLD` blocked. `main` reads the current signal mask with `sigprocmask`, then returns `0` if `SIGCHLD` is not blocked and `1` otherwise. Study note: tiny but high-signal for startup environment correctness.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo-addr.c`
Purpose: test that `siginfo_t.si_addr` reports the faulting address. `main` mmaps a `PROT_NONE` page into global `p`, installs an `SA_SIGINFO` SIGSEGV handler, and writes to `p`; the handler compares `info->si_addr` to `p`, calls `pass()` if equal, then `_exit(0)`. Risk/study note: depends on `mmap`/signal semantics and intentionally exits from the handler.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo-infcall.c`
Purpose: validate `siginfo_t` during inferior function calls and self-signaling. It installs an `SA_SIGINFO` handler for `SIGUSR1`, asserts `siginfo->si_signo` and `si_pid == getpid()`, calls `callme()` as a likely infcall target, raises `SIGUSR1`, then sleeps. Study note: the pass/fail helpers are trivial because signal metadata is the real subject.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo-obj.c`
Purpose: capture `siginfo_t` fields into ordinary locals for debugger inspection. Like `siginfo-addr.c`, it faults on a `PROT_NONE` mapping, but the handler copies `si_errno`, `si_signo`, `si_code`, and `si_addr` into locals before `_exit(0)` at a marked breakpoint. Study note: local copies avoid macro/ABI access issues when GDB inspects the handler frame.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo-thread.c`
Purpose: thread-origin SIGSEGV `siginfo_t` test. It sets up a protected mapping and `SA_SIGINFO` handler, then starts `segv_thread` via `pthread_create`; the thread faults by writing through `ptr`, and the handler copies `siginfo_t` fields into locals before `_exit(0)`. Risk/study note: useful for checking thread attribution and signal delivery context.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/siginfo.c`
Purpose: portable signal-info fixture with and without `SA_SIGINFO`. It installs a `SIGVTALRM` handler, arms a one-shot virtual timer with `setitimer`, and spins on volatile `done` until the handler sets it. Study note: compile-time branching allows the same test to cover old targets lacking `SA_SIGINFO`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/signals-state-child.c`
Purpose: dump signal disposition and mask state for all signals. `main` optionally writes to `stdout` or `OUTPUT_TXT`, iterates `1..NSIG-1`, queries `sigaction` and current mask, and prints handler kind, per-signal mask bits, flags, and whether the signal is blocked. Risk/study note: this is OS-interface heavy; invalid signal numbers are explicitly handled via `EINVAL`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/signals.c`
Purpose: stepping-through-signal-trampoline fixture. It installs handlers for `SIGALRM`/`SIGUSR1` when present, increments global `count` around `alarm()` calls and helper calls `func1`/`func2`, and returns the count. Study note: repeated alarms create asynchronous interrupts interleaved with normal stepping.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/signed-builtin-types-lib.c`
Purpose: shared-library side for signed builtin type handling. It defines `short_var`, `int_var`, `long_var`, `char_var`, and `foo()` that combines them into a known result, mainly to ensure signedness and cross-module symbol types are visible. Study note: comments imply the arithmetic should resolve to zero.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/signed-builtin-types.c`
Purpose: main executable consuming `foo()` from the companion library. `main` stores `foo()` into `result` and returns it, giving GDB a simple cross-object typed call/result. Study note: all interesting type metadata lives in the library globals.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/signest.c`
Purpose: nested/reentrant signal handling test. `bowler()` dereferences volatile `p == NULL`, `keeper()` is installed with `SA_NODEFER` so the same fault can recurse up to three times, then `_exit(0)`; `main` installs handlers for SIGSEGV/SIGBUS and calls `bowler()`. Risk/study note: intentionally stresses recursive signal frames and unwinding.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/signull.c`
Purpose: test null data/code accesses and recovery with `sigsetjmp`/`siglongjmp`. It defines four `enum tests` modes, volatile pointers `data`, `code`, `desc`, a handler `keeper()` that longjmps, and `bowler()` that attempts null reads/writes/function calls depending on `test`; `main` loops through repeated fault/recovery cycles. Risk/study note: descriptor-call mode specifically targets architectures with function descriptors.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sigrepeat.c`
Purpose: flood GDB with rapidly repeating timer signals. Two handlers track `done[]`/`repeats[]` for `SIGALRM` and `SIGVTALRM`, disable timers and ignore the signal after enough repeats, and busy-wait on `sigpending` to force back-to-back delivery; `main` installs both handlers and arms repeating timers. Risk/study note: this deliberately creates hostile async conditions and may expose scheduler/timer portability issues.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sigstep.c`
Purpose: step behavior under frequent timer signals. Global `itime`, `action`, enum-visible `itimer`, and volatile flags `done`, `dummy`, `no_handler` let `main` repeatedly arm a timer, wait for the handler, and retry with `ITIMER_REAL` if `ITIMER_VIRTUAL` fails. Study note: multiple writes in `handler` and around the wait loop are deliberate to test next-PC logic across asynchronous stops.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sizeof.c`
Purpose: check `sizeof` evaluation, padding visibility, and char signedness. It defines many padded structs around scalar fields, helper `fill()`/`fill_structs()` to populate bytes, then `main` computes several `sizeof` values and signed/unsigned char conversions. Study note: filled padding helps GDB display raw memory/layout differences instead of zeroed structure holes.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-inline.c`
Purpose: skip-file/function behavior with inline functions. `foo()` is always-inline and calls external `bar()`, `main` drives both direct and stepped-over inline cases via `baz(foo())`, and `test_skip_file_and_function()` traverses local `test_skip`, external `skip1_*`, then aborts in `end_test_skip_file_and_function()`. Risk/study note: the differing control paths are there to exercise GDB’s skip logic for inline vs non-inline frames.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-solib-lib.c`
Purpose: simple shared library for skip-solib tests. It defines `multiply` and `square`, where `square` calls `multiply`; this gives a tiny DSO call graph for step/skip behavior across library boundaries. Study note: intentionally minimal to isolate “step into solib or skip it” decisions.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-solib-main.c`
Purpose: main executable for skip-solib tests. It declares external `square`, calls `square(0)`, stores into `s`, and returns it. Study note: all interesting stepping occurs in the shared library.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-tree-1.c`
Purpose: one of several translation units used to test file-tree-based skip rules. It defines static volatile `global_var_1` and `func1()` that increments it, keeping the function non-empty. Study note: path placement, not code complexity, is the key property.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-tree-2.c`
Purpose: same role as `skip-tree-1.c` for `func2()` and `global_var_2`. It exists to give another file path in a different directory tree for skip matching tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-tree-3.c`
Purpose: same pattern for `func3()` and `global_var_3`. Study note: debugger-side file pattern matching is the real subject.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-tree-4.c`
Purpose: same pattern for `func4()` and `global_var_4`, adding yet another path depth. Study note: the code just prevents the function from being optimized into nothing.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip-tree.c`
Purpose: driver for tree-based skip tests. `main` increments `global_var`, calls `func1..4` with comments naming their intended file-tree locations, calls local `func5()`, increments again, and returns. Study note: sequencing makes it easy for the `.exp` test to confirm which calls were stepped into vs skipped.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip.c`
Purpose: baseline skip-file/function test without inline complication. `main` uses the comma operator to sequence `bar()` and `foo()` inside `baz(...)`, then runs `test_skip_file_and_function()` which enters external `skip1_*` before aborting in `end_test_skip_file_and_function()`. Study note: the comma operator ensures distinct call sequencing on a single source expression.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skip1.c`
Purpose: companion file for skip tests. It defines `bar`, `baz`, private `test_skip`, and exported `skip1_test_skip_file_and_function()` that calls the private helper, giving GDB a second file and symbol to skip selectively.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/skipcxx.cc`
Purpose: C++ namespace-aware skip test. It defines `somename::func()` and `main` that calls it, giving GDB a namespaced symbol for skip commands. Study note: useful for checking C++-qualified name matching.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/so-disc-shr.c`
Purpose: tiny shared library for shared-object discovery tests. It exports `shrfunc()` printing `"in shrfunc\n"` via `stdio.h`. Study note: enough behavior to confirm that the DSO loaded and a symbol resolved.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/so-impl-ld.c`
Purpose: executable linked against implementation-defined shared libraries. `main` calls external `solib_main` twice, passing and reusing results. Study note: the test is about loader/shared-library interaction, so the function body is delegated entirely to the DSO.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-abort-lib.c`
Purpose: shared library that aborts when entered. It exports `callee()` calling `abort()`, depending on `stdlib.h`. Study note: good for testing stop reporting when a signal originates in DSO code.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-abort.c`
Purpose: main executable for shared-library abort tests. `main` simply calls external `callee()` then would return `0`; in practice `abort()` in the DSO should prevent normal return. Study note: crisp separation of caller and crashing callee aids backtrace checks.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-bad-entry-addr-lib.s`
Purpose: hand-written assembly DSO crafted to expose a bad-entry-address bug. It defines `lib_var` in `.rodata` and a dummy executable `.not_text` section solely to force an extra LOAD segment, affecting how GDB derives text section indices. Risk/study note: segment layout, not executable behavior, is the essence here.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-bad-entry-addr.c`
Purpose: main executable for the bad-entry-address DSO test. `main` returns imported `lib_var`, ensuring the assembler-built DSO is referenced. Study note: runtime logic is trivial because ELF segment metadata is the target.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-disc.c`
Purpose: shared-library discovery test using runtime loading. `main` opens `SHLIB_NAME` with `dlopen`, resolves `shrfunc`, calls it, then closes the handle; Windows and POSIX loader APIs are abstracted with macros. Study note: this is a standard load/call/unload pattern used to test GDB’s solib notifications.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-display-lib.c`
Purpose: library side for variable-display tests across DSOs. It defines globals `a_global`, optional `b_global` controlled by `NO_B_GLOBAL`, `c_global`, and `foo()` summing the available globals. Study note: conditional compilation lets tests exercise symbol disappearance without changing call structure.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-display-main.c`
Purpose: executable side for display tests. It defines `main_global`, local/static locals in `bar()` with a marked return expression, calls `bar()`, then returns `foo()` from the library. Study note: this gives GDB both local/static/main and DSO globals to display in one run.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-overlap-lib.c`
Purpose: DSO for overlapping-symbol tests. It exports `libsym()` and optionally `libsymb()` under `SYMB`, letting the harness build slightly different symbol sets. Study note: intended for address/symbol overlap scenarios, not program behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-overlap-main.c`
Purpose: long-lived executable for overlap tests. `main` sleeps for 60 seconds and returns `1`, giving GDB time to inspect loaded overlapping symbols. Study note: the sleep is the point.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-probes-nosharedlibrary.c`
Purpose: empty executable for a “no shared library probes present” case. `main` returns `0`. Study note: negative coverage is the goal.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-search-lib1.c`
Purpose: first shared library in a mutually-calling pair used for solib search-path tests. It exports `lib1_array/lib1_size`, `lib1_func1()` calling `lib2_func2()`, optional `lib1_spacer()` under `RIGHT` to shift relative addresses, and `lib1_func3()` calling `lib2_func4()`. Study note: the `RIGHT` conditional intentionally makes “wrong library picked” detectable in backtraces and symbol offsets.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-search-lib2.c`
Purpose: second library in the search-path test pair. It mirrors lib1 with `lib2_array/lib2_size`, `lib2_func2()` calling back into `lib1_func3()`, optional `lib2_spacer()` under `RIGHT`, and `lib2_func4()` calling `break_here()`. Study note: cross-library recursion creates a backtrace that is sensitive to choosing the correct DSO build.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-search.c`
Purpose: driver for solib search tests. `main` calls `lib1_func1()` to enter the cross-library chain, and local `break_here()` acts as the eventual breakpoint target. Study note: the executable just anchors the two DSOs.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-search.h`
Purpose: shared declarations for the solib-search test family. It declares the cross-library call-chain functions and `break_here()`, tying together `solib-search.c`, `-lib1.c`, and `-lib2.c`. Study note: this header makes the inter-library recursion explicit.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-symbol-lib.c`
Purpose: library for symbol-resolution tests when names overlap main and DSO. It exports `foo()` and `foo2()` that print library-specific messages via `stdio.h`. Study note: string differences let GDB users confirm which definition was invoked.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-symbol-main.c`
Purpose: executable counterpart for overlapping symbol names. It declares external `foo`, defines local `foo3` and local `foo2`, prints `"in main"`, calls library `foo()`, then local `foo3()`. Study note: having both main and DSO define `foo2` is useful for symbol lookup ambiguity tests even though `foo2` is not called.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-vanish-lib1.c`
Purpose: first DSO in the “library file renamed away after load” test. It exports `foo(int)` that delegates to external `bar(int)`, so calling it traverses into a second DSO. Study note: cross-DSO call chain remains valid even after the on-disk file disappears.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-vanish-lib2.c`
Purpose: second DSO in the vanish test. It exports `bar(int)` returning `y + 1` at a marked breakpoint. Study note: this is the actual stop site after the first library is renamed away.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-vanish-main.c`
Purpose: driver for testing DSOs whose backing file vanishes after load. It `dlopen`s `VANISH_LIB`, renames the file to `*.renamed`, resolves and calls `foo`, closes the handle, then renames the file back; dependencies include `dlfcn.h`, `errno.h`, `stdio.h`, `stdlib.h`, `string.h`. Risk/study note: this intentionally decouples loaded mappings from the filesystem to test GDB’s resilience.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib-weak.c`
Purpose: minimal executable for weak-symbol-in-solib testing. `main` calls external `foo()` and returns `0`; the interesting semantics are in how that symbol is resolved/loaded.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/solib1.c`
Purpose: simple shared-library entry function for several solib tests. `solib_main(int)` squares its argument and has comment markers at the computation and return lines. Study note: stable line markers make it easy to verify step/break behavior inside the DSO.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/source-dir.c`
Purpose: placeholder program for source-directory path resolution tests. `main` returns `0`; debugger-side source lookup is the point.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/source-execution.c`
Purpose: basic source-command execution fixture. Three empty static functions `func1..3` are called in sequence from `main`, providing simple stepping/command-source targets. Study note: stripped-down call sequence makes source-command behavior obvious.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/source-open.c`
Purpose: tiny source-open/display target. `main` prints a fixed string with `printf` and returns `0`, ensuring there is at least one executable source line and a libc call. Study note: suitable for tests that open/show source rather than inspect complex runtime state.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/source-search.c`
Purpose: source search/line-navigation fixture. `main` is mostly a dense block of numbered comments from lines 21–125 and returns `0`, giving GDB deterministic textual anchors. Study note: the comments themselves are the test data.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/ss.h`
Purpose: shared struct definition for `shmain.c`/`shr1.c`. It declares `struct s { int a; int b; }`, enabling by-value and by-pointer struct argument tests across translation units.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sss-bp-on-user-bp-2.c`
Purpose: breakpoint-on-user-breakpoint edge case using labels and inline asm on one line. `test()` contains `label:` and `label2:` around `asm("nop")`, and `main` just calls `test()`. Study note: the single-line requirement matters for breakpoint location coalescing.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sss-bp-on-user-bp.c`
Purpose: simple line-based breakpoint fixture. `main` mutates volatile `i` on successive lines, with a comment marking the intended breakpoint site. Study note: volatility keeps the writes materialized.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/stack-checking.c`
Purpose: test backtraces with compiler-emitted stack-checking prologues. It expects compilation with `-fstack-check`, defines `small_frame`, `medium_frame` with a 16KB array, and `big_frame` with a ~512KB array, each calling `small_frame()`. Risk/study note: the source only makes sense with the specific compiler option, since the interesting part is the generated prologue shape.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/stack-protector.c`
Purpose: minimal stack-protector stepping/breakpoint target. `foo(int)` returns `a + 7` at a marked line, and `main` returns `foo(5)`. Study note: compiler-added canary/prologue/epilogue code is the real subject.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/stale-infcall.c`
Purpose: detect stale stack-memory effects after inferior calls that `longjmp`. `infcall()` longjmps out, `run1()` allocates half-size stack buffer, `run2()` allocates a full-size buffer and verifies it is zeroed against static `buf_zero`, and `main` sequences `setjmp`/`longjmp` cases to reach labeled pass/fail points. Study note: this targets debugger corruption of inferior stack frames across injected calls.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/stap-probe.c`
Purpose: SystemTap SDT probe emission test with varied argument types. Depending on `USE_SEMAPHORES` it defines semaphore variables in `.probes`, includes `<sys/sdt.h>`, emits probes in `f`, `m1`, `m2`, `pstr`, `use_xmm_reg`, and `m4`, and drives them from `main` through struct `funcs`. Risk/study note: probe notes, optional semaphores, and SSE register arguments are ABI/toolchain-sensitive; the source is mainly a probe-generation harness.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/start-cpp.cc`
Purpose: C++ `start`-command fixture with a namespaced `main`. Namespace `foo` defines `foo::main()` returning `1`, and global `main()` delegates to it. Study note: useful for ensuring GDB starts at the real program entry, not a same-named namespaced function.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/start.c`
Purpose: simple `start`/stepping target with two helpers. Globals and helpers `foo()`/`bar()` increment/decrement `x`, and `main()` calls them before returning. Study note: enough structure to test stopping at `main` and stepping into/out of small functions.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/starti.c`
Purpose: `starti` fixture with a constructor. Global `x` is set in `ctor()` marked `__attribute__((constructor))`, then `main()` returns `0`. Study note: constructor execution before `main` is the critical aspect for instruction-level startup tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/startup-with-shell.c`
Purpose: observe argv as seen by an inferior started via a shell. `main` iterates `argv` and prints `ARG i = ...` using `stdio.h`. Study note: output makes shell quoting/argv transformation visible.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-break.c`
Purpose: stepping in the presence of loop breakpoints. `main` loops forever while volatile `i > 0`, incrementing `i` twice on marked lines. Study note: infinite growth keeps the loop alive so GDB can test step/continue interactions around breakpoints inside loops.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-bt.c`
Purpose: stepping/backtrace test that ensures a breakpoint on the very first instruction of `hello()` is actually hit. It defines `hello()`, then calls it indirectly through function pointer `ptr` from `main`, with comments explaining a powerpc64le entry-point nuance. Study note: indirect call is a portability workaround for entry-point/prologue differences.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-indirect-call-thunk.c`
Purpose: step-through indirect call thunk test. `thrice(int (*op)(int), int x)` calls function pointer `op` three times, `inc` increments by one, and `main` computes `thrice(inc, 40)`. Study note: line comments (`inc.1`, `thrice.2`, etc.) give precise step expectations around indirect calls.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-into-other-file.c`
Purpose: test stepping into code textually included from another file. `foo()` writes global `var` then `#include`s `step-into-other-file.h`, which contains `return 1;`; `main` returns `foo()`. Study note: debug/source attribution across textual inclusion is the key edge case.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-into-other-file.h`
Purpose: included source fragment for `step-into-other-file.c`. It consists only of `return 1;`, so it exists solely to create executable code attributed to another source path.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-line.c`
Purpose: test `step`/`next` with `#line` remapping. `f1` and `f2` interleave calls to `dummy` with `#line` directives switching between `step-line.c` and synthetic `step-line.inp`, and `main` drives the functions. Risk/study note: line-table fidelity is the whole point; source locations intentionally jump between files.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-over-clone.c`
Purpose: stress stepping over Linux `clone()` calls. It allocates stacks, spawns multiple threads with `clone_fn`, uses `pthread_mutex_t global_lock` and `global_thread_count` to detect startup, sets an alarm timeout, then waits until all threads decrement the count before calling `marker()`. Risk/study note: GNU/Linux-specific `clone` semantics and displaced stepping interactions are central.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-over-exit.c`
Purpose: step-over behavior when children `_exit` while parent/child both hit markers. `main` forks twice: the first child exits immediately, the second child calls `marker()` then exits, while the parent also calls `marker()`. Study note: distinguishes stepping over fork/exit without conflating parent and child stop events.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-over-fork.c`
Purpose: repeated `fork`/`exit` stepping test. `main` forks three times, each child calls `exit(0)` at a marked site, and the parent eventually reaches `marker()`. Study note: repetition helps catch state leakage across multiple fork events.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-over-vfork.c`
Purpose: `vfork` variant of the step-over-fork test. `main` performs three `vfork()` calls, each child `_exit(0)`, with error handling on `-1`, then reaches `marker()`. Risk/study note: `vfork` has stronger parent/child execution constraints, so debugger stepping bugs here differ from ordinary `fork`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-resume-infcall.c`
Purpose: test resuming/stepping after inferior calls with conditional breakpoints. `cond()` increments volatile `cond_hit`, `func()` returns `0` at a marked site, and `main` stores `func()` into `i` on a line that has another instruction afterward, then does extra dummy calls. Study note: the post-call instruction on the same line is intentional to test resume location selection.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-sw-breakpoint-adjust-pc.c`
Purpose: software-breakpoint PC-adjustment test. Macro `INSN` emits `nop`; `test_user_bp()` and `test_step_resume()` place same-sized instructions around marked breakpoint sites, with `foo()` as a call target. Study note: the exact instruction size relative to `decr_pc_after_break` is the crux, so this is architecture-sensitive.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-symless.c`
Purpose: compare stepping through functions with and without symbols/debug info. Static volatile `v` is incremented in `symless()` and `symful()`, and `main` calls them in order. Study note: intended to be compiled/stripped so one function lacks symbol richness.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-test.c`
Purpose: broad stepping test covering `next`, `step`, `stepi`, `nexti`, and large-struct-by-value calls. It uses global `myglob`, `callee()`, a large `struct rhomboidal`, and `large_struct_by_value()` after initializing array contents with `memset`; `exit(0)` ends the run. Study note: comments tag exact expected stop modes, and the large struct is there to force nontrivial calling convention behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/step-through-epilogue.c`
Purpose: verify stepping through function epilogues. `multiply` and `square` are tiny functions with comments marking epilogue lines, and `main` exercises direct and nested calls. Study note: important for debuggers that otherwise skip or misattribute return-sequence instructions.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/store.c`
Purpose: extensive “store into register-resident value” test across scalars, structs, and bitfields. It defines `add_*` and `wack_*` functions for many scalar types using `register` parameters/locals, struct-return helpers `add_struct_*`/`wack_struct_*`, and bitfield-return helpers `wack_field_*`; `main` calls all of them in current-frame and up-frame scenarios. Risk/study note: heavily ABI/compiler dependent, especially where register allocation, small-struct returns, and bitfield packing differ.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/structs.c`
Purpose: large aggregate-return/argument torture test. It defines typedef chains `tA..tR`, structs `struct1..struct18`, initialized globals `foo1..foo18`, returners `fun1..fun18`, consumers `Fun1..Fun18`, mass-reset helper `zed()`, and a long loop in `main` that repeatedly zeroes then repopulates `L1..L18`; it also seeds `chartest[256]`. Study note: this is designed to expose debugger and ABI issues with many differently sized aggregate types, not to implement useful logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/structs2.c`
Purpose: register-parameter struct/debug test for small integer types. `main` calls `param_reg` twice with positive/negative values, `bkpt` marks progress, and `param_reg` rewrites its register parameters around calls to `dummy()`. Study note: useful for checking how GDB displays/modifies register-passed narrow integers.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/structs3.c`
Purpose: nested-struct and typedef alias test. It defines `struct One`, `struct Two` containing `One`, globals `two`, pointers `onep`/`twop`, and `main` writes `onep->x = twop->y`. Study note: small but good for member-path resolution through typedefs and nested aggregates.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/style-interp-exec-mi.c`
Purpose: placeholder inferior for MI style/`interpreter-exec` tests. `main` returns `0`; debugger output formatting is the real target.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/style.c`
Purpose: syntax-highlighting/style fixture. It intentionally begins with leading blank lines, defines `SOME_MACRO`, enum `etype`, structs `some_struct` and `just_bitfield`, globals with representative initializers, and `main` calling `some_called_function()` at a marked line. Study note: source text variety, not runtime behavior, drives the test.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sum.c`
Purpose: simple summation function used as a debugger sample. `sum(int *list, int low, int high)` iterates from `low` to `high`, accumulating into `s`, with a comment marking the stop site. Study note: compact loop makes it a classic watch/stack/value-inspection target.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sym-file-lib.c`
Purpose: shared library loaded via the custom symbol-file loader tests. It exports `bar()`, `foo(int)`, and `baz(int)` with comment-marked breakpoint lines. Study note: these are the symbol targets dynamically added/removed from GDB’s symbol table.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sym-file-loader.c`
Purpose: miniature ELF shared-library loader used to test `add-symbol-file`/`remove-symbol-file` without the system dynamic linker. Important pieces are the LP64/ILP32 type selection, `GET/GETADDR` access macros over external ELF structs, `struct segment`/`struct library`, segment `load`/`unload`, `get_origin`, `load_shlib`, section/symbol-table finders, `translate_offset`, and `lookup_function`; dependencies include ELF headers from binutils, `mmap`, and `readlink`. Risk/study note: this code is intentionally simplified and assumes matching host/ELF class, permissive RWX mappings, and no relocations, so it is test harness code rather than a robust loader.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sym-file-loader.h`
Purpose: public interface for the mini loader. It forward-declares `struct library` and declares `load_shlib`, `unload_shlib`, `lookup_function`, and `get_text_addr`. Study note: clean separation lets `sym-file-main.c` stay focused on debugger interaction.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/sym-file-main.c`
Purpose: driver for runtime symbol-file add/remove tests. It loads `SHLIB_NAME` with the custom loader, gets the text address, calls no-op hooks `gdb_add_symbol_file`/`gdb_remove_symbol_file`, resolves and calls `bar` and `foo`, unloads, reloads, then resolves and calls `baz`; integration depends on `sym-file-loader.h`. Study note: the fake GDB hook functions exist solely so the test harness can set breakpoints/calls there.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/symbol-alias.c`
Purpose: consumer side of symbol-alias tests. It defines `struct S`, calls external `func_alias()`, and returns an expression using the returned struct pointer. Study note: both function and variable aliases are actually defined in the companion file.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/symbol-alias2.c`
Purpose: definition side of alias tests. It defines `struct S`, globals `g_var_s`, `g_var`, `g_def_var`, function `func`, aliases `func_alias`, `g_var_s_alias`, `g_var_s_alias2`, `g_var_alias`, `g_def_var_alias`, and `g_def_var_alias2`, with a C++ asm-name workaround. Study note: this file is about how aliases appear in debug symbols, including alias chains.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/symbol-without-target_section.c`
Purpose: single global `symbol_without_target_section` for a symbol-table edge case. Study note: no code is needed because the test is about symbol metadata lacking a target section.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/symfile-warn.c`
Purpose: intentionally empty source for warning-path tests around symbol files. Study note: absence of code is the test condition.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/symlink-sourcefile.c`
Purpose: source-file/symlink resolution test. Static `foo()` returns `0` at a marked breakpoint, and `main` returns `foo()`. Study note: the filename/path relationship outside the source matters more than runtime.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/symtab-search-order-1.c`
Purpose: defines one used static global `static_global = 23` for symbol-table search-order tests. Study note: the `used` attribute ensures emission despite no references.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/symtab-search-order-shlib-1.c`
Purpose: shared-library side of search-order tests. It defines private `static_global = 42` and exported `shlib_1_func()` returning it. Study note: contrasts with main-program/static symbols in other files to test precedence rules.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/symtab-search-order.c`
Purpose: executable for symtab search-order tests. `main` calls `shlib_1_func()` and stores the result in `x` so the DSO is retained in the link. Study note: the return value itself is irrelevant; DSO presence is what matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tailcall-msym.c`
Purpose: test tail-call reasoning when manual/minimal symbols overlap code. `caller()` invokes `callee()` and then increments `global_var` twice as filler where a fake `dummy_func` symbol may later overlap; `main` just calls `caller()`. Study note: the post-call filler is essential because the test wants code after the call site.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/template.c`
Purpose: tiny template/next-line fixture. `main` initializes `i` and returns it at a comment-marked line. Study note: likely used as a generic source skeleton in tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/term.c`
Purpose: terminal-attribute test. It captures current termios into static `t`, calls `break_here()`, clears `ECHO`, applies with `tcsetattr`, reads attributes again, and hits more `break_here()` calls. Study note: GDB can inspect how inferior TTY settings change across execution.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/testenv.c`
Purpose: verify inferior environment propagation and unsetting. `main` iterates `envp`, prints variables whose names start with `TEST_GDB`, counts them, prints the total, and stops at a marked return. Study note: direct `envp` scanning makes changes visible without extra libc indirection.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/thread-bp-multi-loc.c`
Purpose: breakpoint-with-multiple-locations test around inlined code. Always-inline `foo()` loops writing `global_var`, `bar()` resets then calls `foo()`, and `main` calls `foo`, `bar`, then `foo` again. Study note: multiple inline expansion sites are what create multi-location breakpoints.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tls-dlobj-lib.c`
Purpose: parameterized TLS DSO generator. Using macro `N` plus token-pasting helpers, it defines four `__thread` variables (`tbss` and initialized `tdata`) and paired getter/setter functions `get_tls_libN_var` / `set_tls_libN_var` that switch on `which`. Study note: one source builds many DSOs with distinct TLS symbol names, ideal for loader/TLS visibility tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tls-dlobj.c`
Purpose: complex TLS test with dynamic loading/unloading of multiple DSOs. It defines main-program TLS vars, `set_tls_main_var`, `load_dso()` that `dlopen`s a DSO and resolves setter/TLS symbols, then `main` repeatedly loads/unloads `OBJ1..OBJ4`, updates TLS values through function pointers `s0..s11`, and hits many `use_it(0)` breakpoints. Risk/study note: this is explicitly about TLS object lifetime across `dlclose`/`dlopen`; ordering and value patterns encode expected visibility.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tls-multiobj.c`
Purpose: TLS test across multiple statically linked objects/DSOs. It defines main-program TLS vars, declares TLS vars from three libraries, writes all of them to distinctive values, calls `lib1_func`/`lib2_func`/`lib3_func`, then rereads main TLS vars through `use_it`. Study note: the source is checking that GDB can resolve TLS variables from several modules at once.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tls-multiobj1.c`
Purpose: first TLS companion object. It defines `tls_lib1_*` thread-local variables and empty `lib1_func()`. Study note: the empty function mainly ensures the object is linked and accessible.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tls-multiobj2.c`
Purpose: second TLS companion object. It defines `tls_lib2_*` TLS variables and empty `lib2_func()`, mirroring the first library.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tls-multiobj3.c`
Purpose: third TLS companion object. It defines `tls_lib3_*` TLS variables and empty `lib3_func()`, completing the multi-object TLS set.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/tls-nothreads.c`
Purpose: single-thread TLS baseline test. It defines three zero-initialized `tbss` TLS vars, three initialized `tdata` TLS vars, writes them to new values in `main`, and feeds them through `use_it` to keep them live. Study note: this isolates TLS variable handling from multithreading complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/traced-thread.c`
Purpose: reproduce failure when one non-main thread of a process is already ptrace-traced by another process. Parent/child communicate a thread TID over `pipe`, child creates a background thread `block()` that records `bg_tid` and sleeps, parent `PTRACE_SEIZE`s that TID then also sleeps. Risk/study note: Linux-specific `ptrace`/`gettid` semantics are fundamental; the goal is to deny GDB clean attach to the whole process.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/twice.c`
Purpose: tiny “call a function twice-ish” sample with relaxed formatting. `nothing()` returns local `x = 3`, `main` stores it in `y`, prints `"hello"`, and returns `0`. Study note: likely used for simple stepping or breakpoint persistence tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/type-and-typedef.c`
Purpose: exercise debugger handling of structs and typedefs that share or intentionally mismatch names. It defines `struct foo` plus typedef `foo`, distinct `struct bar`, typedef `bar` aliased to `struct foo`, one-line `typedef struct baz ... baz`, then volatile globals `obj1..obj5` of each naming form; `main` sums their `.b` fields. Study note: this is specifically about name resolution, not data flow.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/type-opaque-lib.c`
Purpose: shared-library provider of full definitions for types that are opaque or empty in the main program. It defines filled structs/unions named `struct_libtype_*` and `union_libtype_*` plus global instances to force emission. Study note: paired with `type-opaque-main.c` to test whether GDB can resolve opaque types from loaded DSOs.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/type-opaque-main.c`
Purpose: executable side of opaque-type resolution tests. It forward-declares opaque struct/union types, defines empty and differently filled versions for others, then creates volatile pointers of each kind and returns the sum of their cast addresses. Study note: the mismatch between main and library type knowledge is deliberate to test cross-object type completion.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unload.c`
Purpose: dynamic unload/reload test across two different shared libraries expected to reuse an address range. It abstracts loader APIs for Windows/POSIX, loads `SHLIB_NAME`, resolves and calls `shrfunc1`, closes it, then loads `SHLIB_NAME2`, resolves/calls `shrfunc2`, and closes again, with comments marking post-close states. Study note: breakpoint and solib bookkeeping across address reuse is the real target.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unloadshr.c`
Purpose: first unload-test shared library. It exports `shrfunc1(int)` returning `x * 10` at a marked breakpoint. Study note: simple arithmetic makes it easy to distinguish from the second DSO.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unloadshr2.c`
Purpose: second unload-test shared library. It exports `shrfunc2(int)` returning `x * 100` at its own marked breakpoint. Study note: differing scale factor helps confirm the correct DSO is active after reload.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/until-in-tailcall.c`
Purpose: `until` behavior around optimized tail calls. `normal_function` and `tailcall_function` are `noinline,noclone`, with the latter intended to compile as a tail call; `worker_func` increments `global_var` around a marked line, and `main` computes `result = tailcall_function(42)`, subtracts `global_var`, then calls `worker_func()`. Risk/study note: the test only makes sense if the compiler actually emits a tail call at `-O2`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/until-trailing-insns.c`
Purpose: `until` behavior with trailing instructions and assembly labels. `main` contains global asm labels for key points (`main_label`, `loop_start`, `loop_condition`, etc.), a `while (1)` loop breaking at `i >= 10`, and comment tags on each source line. Study note: explicit labels let the harness reason about instruction addresses beyond source lines.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn-amd64-2.s`
Purpose: hand-written AMD64 assembly variant for per-instruction unwind testing with an unusual `push $.L1; ret` control transfer in `foo`. It provides CFI for `foo`/`bar`, frame setup/teardown, and a call from `bar` to `foo`. Risk/study note: this is ABI/unwinder-specific; the crafted control flow is meant to stress instruction-by-instruction frame reconstruction.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn-amd64.s`
Purpose: richer AMD64 assembly unwind test including debug info sections. It defines `foo`/`bar` with partial CFI, `.loc` line mappings to `unwind-on-each-insn-foo.c`, and full `.debug_info`, `.debug_abbrev`, `.debug_aranges`, and `.debug_str` payloads. Study note: hand-authored DWARF and intentionally missing/odd CFA updates are the core of the test.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn-foo.c`
Purpose: source counterpart for the unwind-on-each-instruction assembly tests. It defines trivial `foo(const char *)` and `bar(const char *)` calling `foo(s)`, supplying canonical source lines for the assembler-produced debug info. Study note: semantics are irrelevant; source/line identities are what matter.


