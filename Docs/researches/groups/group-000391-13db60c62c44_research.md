## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-unwind.py`
Exercises GDB’s Python unwinder API end-to-end: `TestUnwinder` builds `FrameId`/`unwind_info`, probes register lookup by name and number, and intentionally records API error strings in globals like `add_saved_register_errors` and `read_register_error`. It also registers helper unwinders (`simple_unwinder`, `validating_unwinder`, `bad_object_unwinder`) to capture `PendingFrame` metadata and bad-return-object behavior; major risk is hard-coded AMD64 frame/register assumptions and broad exception swallowing that converts failures into “no unwind”.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-value-cc.cc`
C++ inferior for Python value tests, with inheritance (`B : A`), overloaded operators, anonymous unions, typedefs, refs, pointers, and shadowed field names (`A::a` vs `B::a`). `func` materializes a wide spread of local shapes at a single breakpoint, so debugger-side tests can inspect method calls, base qualification, unions, and typedef resolution; risk is compiler/debug-info variation around optimized locals and C++ ABI details.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-value.c`
General-purpose C/C++ value-inspection inferior containing arrays, structs, unions, enums, function pointers, embedded NUL strings, heap-backed flexible-like string storage, and under `__cplusplus` some polymorphic objects and reference cases. `main` deliberately initializes diverse values and leaves a breakpoint after `save_argv = argv`; dependencies are libc allocation/string APIs, and the main study point is how many common `gdb.Value` edge cases are packed into one frame.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-varobj.c`
Minimal inferior defining `struct test`, a global instance `tval`, and a pointer `test_ptr` to it. Its role is to provide stable data for Python pretty-printer/varobj tests, with essentially no runtime behavior beyond `main`; risk is negligible.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-varobj.py`
Registers a pretty-printer via `gdb.printing.register_pretty_printer` that returns `TestPrinter` for both `test` values and `test *` values. `to_string` always reports `"map"` and `children` yields one synthetic child, so integration is specifically about how varobjs consume pretty-printer text/children rather than about real formatting fidelity.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-watchpoint.c`
Tiny watchpoint inferior: `volatile int i` is updated in a simple counted loop. The `volatile` qualifier is the important configuration because it discourages optimization away from watched writes; integration role is to generate repeated watchpoint hits at a predictable source line.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-watchpoint.py`
Defines `MyBreakpoint`, a Python `gdb.Breakpoint` subclass created as a watchpoint on expression `"i"`. `stop` increments `self.n`, prints a counter, and returns `False`, so the test checks Python-side watchpoint callbacks and non-stopping behavior; integration depends on `py-watchpoint.c` providing the symbol.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-xmethods.cc`
C++ inferior for Python xmethod tests with namespace-scoped classes `A`, `B`, `E`, template `G<T>`, overloaded operators, virtual dispatch, and counters like `a_plus_a`, `b_geta`, `g_mul` to detect whether real C++ methods ran. `main` instantiates representative objects, including shadowed-member case `E::a` vs `A::a`, template calls, and array contents, so debugger-side xmethods can replace or emulate many member operations.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-xmethods.py`
Defines both `SimpleXMethodMatcher`-based and custom `XMethodMatcher`/`XMethodWorker` implementations for classes `dop::A`, `B`, `E`, and template `G<T>`. Important symbols are the worker classes (`E_method_*`, `G_*_worker`) plus precomputed `gdb.Type` handles; integration is through global registration against `gdb` and `gdb.current_progspace()`, with risks around regex-based type parsing and dependence on exact demangled tags.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/python-1.c`
Auxiliary object file exporting `func1` and `func2`. Its only purpose is multi-file symbol/source coverage for Python tests, especially call-site and end-of-program breakpoints from another translation unit.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/python.c`
Main driver that calls `func1` and `func2` declared in `python-1.c`, with comments marking breakpoints at the call site and function end. Integration role is verifying Python/GDB behavior across translation units and known source locations; behavior is intentionally minimal.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/source2.py`
A tiny import-side test script that asserts `__file__` is a string and prints `"yes"` via formatting. Its role is to confirm script execution/import metadata inside GDB’s embedded Python, with almost no internal complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/tui-window-disabled.c`
Simple driver calling `func` ten times with `ATTRIBUTE_NOCLONE` and `noinline` to preserve a visible call/stop stream for TUI event-window tests. Dependency on `attributes.h` is build/configuration relevant; global `volatile int val` gives a stable side effect.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/tui-window-disabled.py`
Implements a Python TUI window type `"events"` that listens to `gdb.events.stop` and `gdb.events.exited`, records event names, and redraws or retitles the window. Global knobs (`perform_valid_check`, `update_title`, `cleanup_properly`) let tests probe lifecycle edge cases; main risks are event-listener cycles and validity-sensitive window access during `close`.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/tui-window-factory.py`
Tests factory-style TUI registration: `register_window_factory` installs `"test_window"` using a callable `TestWindowFactory` that returns `TestWindow`. Constructor/destructor prints are the important observables, making this file mainly about object lifetime, registration semantics, and cleanup ordering.

## `sources/binutils-gdb/gdb/testsuite/gdb.python/tui-window.py`
Registers two Python TUI window types: working `"test"` via `TestWindow` and failing `"fail"` via `failwin`. It exercises title setting/deletion, render-time access to `width`/`height`, and the `gdb.events.tui_enabled` signal through global `tui_enabled`; the key risk is intentional error generation around invalid title deletion and failed constructors.

## `sources/binutils-gdb/gdb/testsuite/gdb.replay/connect.c`
Minimal `main` returning 0, used purely as a replay/connect target. There are no symbols beyond `main`; its value is in being a tiny, deterministic executable.

## `sources/binutils-gdb/gdb/testsuite/gdb.replay/fetch-exec-and-args.c`
Replay test payload that exposes `argc`/`argv` and nulls all argument pointers after a marked breakpoint at `global_counter = 0`. Integration role is letting GDB inspect executable/arguments early in execution; risk is low and behavior is deterministic.

## `sources/binutils-gdb/gdb/testsuite/gdb.replay/missing-thread.c`
Creates a worker thread, waits for a condition variable notification, then sends `SIGTRAP` to the worker with `pthread_kill` and attempts `pthread_join`. The worker loops forever after signaling readiness, so the program is intentionally trap/hang oriented; dependencies are pthreads and signal APIs, and the main study point is thread bookkeeping around replay when a trapped thread becomes problematic.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/aarch64-mops.c`
AArch64 reverse-exec test for MOPS instructions using inline asm `setp/setm/sete`, `cpyp/cpym/cpye`, and `cpyfp/cpyfm/cpyfe` over `dest`/`source` buffers. Register variables pinned to `x19`-`x22` and comment markers define debugger observation points; risk is architecture- and assembler-support specificity.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/amd64-tailcall-reverse.S`
Hand-preserved compiler output for the tail-call reverse test, including DWARF `.debug_*` sections and `DW_TAG_GNU_call_site` entries marking the jump from `f` to `g` as a tail call. It is ABI/debug-info tooling relevant because the test likely validates reverse stepping and call-site interpretation against exact emitted metadata, not just source behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/amd64-tailcall-reverse.c`
Source counterpart to the tail-call test: `f` calls `g`, both `noinline,noclone`, and `v` transitions through `1 -> 2 -> 3`. Its role is to induce an optimizer-generated sibling call that reverse execution must model correctly; the real ABI-interest lies in the compiled assembly and DWARF.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/basic-record-full.c`
Trivial `main` used as the smallest possible target for “record full” style reverse machinery. No special symbols or dependencies; value is baseline harness stability.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/break-reverse.c`
Simple call chain `main -> foo -> bar` mutating global `xyz` at marked lines. It exists to verify reverse breakpoints and state restoration across nested calls, with very low behavioral risk.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/consecutive-reverse.c`
Tests stepping/breakpoints when a single source line (`foo`’s return expression) likely maps to consecutive instructions. Global array `a[7]` prevents full constant folding; study note is line-table granularity versus instruction stepping.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/finish-reverse-bkpt.c`
Reverse-finish test that routes `void_func` through a function pointer `funp` for platform-stable call behavior. The only meaningful state is `void_test`; the integration concern is return-site handling rather than data complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/finish-reverse-next.c`
Checks that reverse-finish lands at the first instruction of the caller’s source line, including PowerPC LEP/GEP distinctions documented in comments. `function1` deliberately calls `function2` through a function pointer and `main` invokes `function1` both directly and indirectly, making ABI entry-point behavior the core study note.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/finish-reverse.c`
Broader reverse-return test covering many scalar return types (`char` through `double`) plus a union `testval` used to detect truncation and preserve interesting bit patterns. Breakpoint comments mark each call site; risk is ABI- and floating-point-format sensitivity, which the NaN-avoidance comments explicitly address.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/fstatat-reverse.c`
Wraps `open("/", O_PATH)` and `fstatat(fd, ".", &buf, 0)` between `marker1`/`marker2`. It is a syscall-recording target; dependency on Linux-specific `O_PATH` and `fstatat` semantics is the main portability risk.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/func-map-to-same-line.c`
Creates two empty callees and invokes `func1(); func2();` on one source line before a follow-up statement. Purpose is reverse-step/next behavior when multiple function calls share one line-table location.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/getrandom.c`
Exercises `getrandom` on a subrange of `buf`, leaving sentinels at `buf[0]` and `buf[5]` to show which bytes changed. It is a syscall-record/reverse target with Linux dependency on `<sys/random.h>` and nondeterministic payload contents.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/getresuid-reverse.c`
Calls `getresuid` and `getresgid` between markers, writing into globals preset to `-1`. Integration role is validating reverse recording of credential-returning syscalls; portability risk is GNU/Linux-specific APIs.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/i386-avx-reverse.c`
Large AVX/VEX reverse-record corpus covering moves, shuffles, broadcasts, arithmetic, comparisons, packs, converts, extracts/inserts, and mixed memory/register forms across many helper functions. Important configuration is inclusion of `precise-aligned-alloc.c` for aligned dynamic buffers and the extensive comment markers naming test regions; risk is very high architecture/assembler/CPU-feature dependence and subtle inline-asm clobber expectations.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/i386-reverse.c`
Small i386 register-state test using inline `inc`/`dec` on all general-purpose registers, including stack/frame registers. Its role is narrow: validate reverse restoration for simple arithmetic flag/register mutations.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/i386-sse-reverse.c`
SSE/SSSE3/SSE4 reverse corpus using local buffers loaded into `xmm` registers and a range of packed/scalar instructions. Functions `sse_test`, `ssse3_test`, and `sse4_test` segment the instruction families; risk is ISA availability and compiler/assembler compatibility.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/i387-env-reverse.c`
x87 environment test: initializes float globals and heap storage, empties the FPU stack, then uses `fsave`, `frstor`, `fstsw`, and constant-loading `fld*` instructions. It is heavily ABI/architecture specific and useful for studying reverse handling of FPU environment versus stack contents.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/i387-stack-reverse.c`
Focused x87 stack-fill test that pushes constants until `st0`-`st7` are populated after an explicit emptying phase. The study point is exact FPU stack reconstruction during reverse execution; there is almost no ordinary C logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/insn-reverse-aarch64.c`
Arch-specific partial implementation for the generic `insn-reverse.c` harness, defining `testcases[]` of AArch64/NEON instruction snippets (`ld1`, `ins`, `bic`, `fmla`, `smlal`, `fcvtzs`). It depends on `testcase_ftype` from the harness and `arm_neon.h`; risk is strict architecture/toolchain coupling.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/insn-reverse-arm.c`
ARM/VFP counterpart defining testcases for external-register loads, moves, and push/pop via `vldr`, `vldm`, `vmov`, `vpush`, `vpop`. Integration is entirely through inclusion by `insn-reverse.c`; comments note `initialize` is a no-op.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/insn-reverse-x86.c`
x86/x86_64 instruction-decoding corpus for `rdrand`, `rdseed`, and `rdtscp`, guarded by runtime CPUID feature checks stored in `supports_rdrand`/`supports_rdseed`. The important integration detail is `initialize()` populating those globals before the harness dispatches testcases; risks are CPU feature availability and register-clobber sensitivity.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/insn-reverse.c`
Common harness for architecture-specific instruction-decoding tests: parses a testcase index, calls arch `initialize()`, then invokes `testcases[test_nr]`. Build-time inclusion of one of `insn-reverse-{aarch64,arm,x86}.c` is the key configuration, and unsupported architectures fall back to an empty testcase array.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/machinestate.c`
State-restoration test across storage classes: register, auto, function-static, module-static, and global variables, with `hide(int)` calls to defeat optimization. Each helper increments a variable at a marked line, so reverse execution can verify machine state beyond just registers.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/maint-print-instruction.c`
Very small target with `x++` and `x--` around `return x`. Its role is likely maintenance/disassembly printing over simple instruction sequences, with no nontrivial dependencies.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/map-to-same-line.c`
Purpose-built line-table stress test: inline asm exports labels (`line1`…`line8`) while each C line contains multiple assignments on one source line. Integration role is verifying that forward/reverse stepping treats a line as a whole despite multiple DWARF entries for the same line.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/ms1.c`
Auxiliary file for `machinestate.c`, exporting `hide(int)` so the compiler cannot easily optimize away state changes in the main test file. It is intentionally trivial but important for cross-TU optimization barriers.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/next-reverse-bkpt-over-sr.c`
Tests reverse-next over a function-pointer call to `callee`, again motivated by PowerPC call behavior. Global `myglob` increments in `callee`; the only real complexity is ensuring the call shape is stable across targets.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/pipe-reverse.c`
Wraps a `pipe(fds)` syscall between markers and exposes `fds` as globals initialized to `-1`. It is a minimal syscall-record target; risk is POSIX dependency only.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/ppc_record_test_isa_2_06.c`
PowerPC ISA 2.06 reverse-record test using vector load `lxvd2x` and `xvsqrtsp`, with globals `vec_xb`, `ra`, `rb`, `rs` staging operand state. The stop comments mark debugger checkpoints; this is highly architecture- and assembler-specific.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/ppc_record_test_isa_3_1.c`
PowerPC ISA 3.1/MMA test mixing scalar `pld`/`brh` and many vector/MMA instructions, including older mnemonic aliases kept for backward compatibility. The file’s main value is explicit operand initialization and stop markers around accumulator-affecting operations; risk is very high dependence on ISA level and toolchain support.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/readv-reverse.c`
Uses `pipe`, `write`, and `readv` with a deliberately permuted `iovec` array so four bytes land out of order in `buf`. This gives reverse execution a visible multi-buffer syscall side effect; dependency is POSIX `readv`.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/recursion.c`
Small recursion-focused reverse-step target where `foo` recurses immediately on its first source line, and `bar` wraps it. The study point is avoiding over-skipping or collapsing multiple recursive frames during reverse stepping.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/recvmsg-reverse.c`
Socket-based syscall test that prepares complex ancillary data (`SCM_CREDENTIALS`, `SCM_RIGHTS`) in `wmsg`, then `sendmsg`/`recvmsg`s over a Unix datagram `socketpair`. It is rich in ABI-visible structures (`iovec`, `msghdr`, `cmsghdr`) and thus valuable for reverse recording of multi-buffer, control-message syscalls.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/rerun-prec.c`
Another minimal `main(argc, argv)` returning 0, used as a control target for rerun/record precision scenarios. No noteworthy internal symbols.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/s390-mvcle.c`
s390-specific reverse test for the string instruction `mvcle`, using fixed registers `r2`-`r5` and a retry loop on overflow (`jo 0b`). Globals `dst` and `src` provide large visible memory effects; risk is complete architecture specificity.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/shr.h`
Shared header declaring `shr1` and `shr2` used by reverse shared-library tests. Its ABI relevance is just the exported function signatures and include guard `GDB_REVERSE_SHR_H`.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/shr1.c`
Implements `shr1(const char *)` as a no-op. Its function is to exist in a separate translation unit / possibly shared object so reverse debugging can cross that boundary.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/shr2.c`
Implements exported `shr2(int)` and local `shr2_local(int)`, both doubling input, with `shr2` storing through local `y`. `shr2` is the symbol intended for cross-module reverse stepping and return-value inspection.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/sigall-reverse.c`
Massive signal-delivery test: dozens of empty handlers, matching `gen_*` functions that either `kill(getpid(), SIG...)` or fall back to directly calling the handler when a signal is unavailable, and `main` that unblocks signals, installs handlers, and triggers them sequentially. The file is explicitly portability-heavy, with many preprocessor guards for aliases/absent signals; the study note is platform signal taxonomy and reverse handling of delivered signals.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/singlejmp-reverse-nodebug.S`
Optimized no-debug assembly for `nodebug`, consisting essentially of `rep; ret`, preserved as emitted object text. Its role is to give the main reverse-jump test a symbol with no line info, stressing stepping across mixed debug/no-debug code.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/singlejmp-reverse-nodebug.c`
Source form of the no-debug helper `nodebug`. By itself it is trivial; its significance comes from being compiled into the no-debug assembly companion.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/singlejmp-reverse.S`
Compiler-generated assembly plus DWARF for `singlejmp-reverse.c`, preserving the sibling jump `f -> g`, call to external `nodebug`, and frame-base location lists. This is tooling-relevant input for exact reverse stepping and line/debug-range behavior, not just a compiled artifact to ignore.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/singlejmp-reverse.c`
Source driver for the single-jump reverse test: `f` tail-jumps into `g`, then `main` calls external `nodebug` between writes to volatile `v`. The combination of tail call plus no-debug callee is the important integration scenario.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/solib-reverse.c`
Shared-library reverse-debug test using `shr1`/`shr2` from `shr.h`, with warm-up calls to force PLT resolution before the actual test region. The comments make clear the goal is to avoid stepping into the dynamic loader during later reverse stepping.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/step-indirect-call-thunk.c`
Small indirect-call stepping test: `apply` takes a function pointer and invokes `inc`, and `main` returns `apply(inc, 41)`. The marked comments suggest the focus is stepping across indirect-call thunks rather than data state.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/step-reverse.c`
Broad reverse stepping target covering straight-line statements, recursive calls, direct calls, instruction stepping, and pass-by-value of a large struct likely lowered via memcpy. Globals and comments (`NEXT TEST`, `STEP TEST`, `RECURSIVE CALL`, etc.) are the key configuration because the debugger script will navigate by them.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/test_ioctl_TCSETSW.c`
Minimal ioctl-recognition target calling `tcsetattr(fd, TCSADRAIN, &term)` to induce the `TCSETSW` ioctl path. Return value correctness is intentionally irrelevant; integration is strictly about syscall decoding/recording.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/time-reverse.c`
Calls `time` (or raw `syscall(SYS_time, ...)` when `USE_SYSCALL` is defined) once before recording to resolve PLT, resets `time_global`, then brackets the recorded call with `marker1`/`marker2`. The macro-controlled call path is the main configuration point.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/until-reverse.c`
Large source-location test mixing recursion (`factorial`), one-line marker calls, and multiline conditionals to exercise reverse `until`/stepping at many breakpoints. External dependencies `marker1`-`marker4` come from another file, and the comments themselves are part of the test contract.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/ur1.c`
Companion file for `until-reverse.c`, exporting marker functions and a small struct/array used by other debugger tests. The one-line function definitions are intentional, stressing breakpoint placement on compact bodies.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/waitpid-reverse.c`
Fork/wait syscall target that sets `status` via `waitpid(-1, &status, 0)` after a child exits `_exit(123)`. Markers isolate the recorded window, and the visible output state is the `status` global.

## `sources/binutils-gdb/gdb/testsuite/gdb.reverse/watch-reverse.c`
Comprehensive reverse-watchpoint workload combining globals, loops, pointer-to-struct indirection, local/static locals in `func2`, recursion, buffer writes, and optional `read` I/O. Marker functions partition phases, and comments explain subtle watchpoint hazards like value-chain reinsertion and same-line instruction placement; this is one of the denser semantic tests in the set.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/addr-bp-gpu-no-deb-info.cpp`
Minimal HIP kernel launch with no useful kernel body, intended for GPU address-breakpoint behavior when device debug info is absent. Dependencies are HIP runtime and `hipDeviceSynchronize`; risk is entirely ROCm/toolchain availability.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/break-kernel-no-debug-info.cpp`
Semantically identical minimalist HIP test for setting/breaking on a kernel without debug info. It serves as a separate scenario in the ROCm testsuite even though the source is tiny.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/code-object-load-while-breakpoint-hit.cpp`
Split host/device test under `#ifdef DEVICE`: device side defines `kernel` calling `break_here` in a loop, host side loads a HIP module from a path, launches `kernel`, then repeatedly loads/unloads the same module. It stresses GDB handling of code-object notifications while a breakpoint is actively hit; important dependencies are HIP module APIs and `rocm-test-utils.h`’s `CHECK`.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/displaced-stepping.cpp`
Simple HIP kernel `do_an_addition` writes `a + b` to device memory, with host-side malloc, kernel launch, copy-back, and asserts. Its role is a clean displaced-stepping baseline for GPU code; risks are limited to standard HIP runtime availability.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/fork-exec-gpu-to-non-gpu-execee.cpp`
Non-GPU execee containing only `break_here_execee()` and `main`. It exists as the target of an `execl` from a GPU-using parent process, so the code is intentionally bare.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/fork-exec-gpu-to-non-gpu-execer.cpp`
GPU-using parent that first launches `kernel1` to initialize the runtime, then `fork`s and `exec`s a non-GPU execee in the child, and finally launches `kernel2` which calls `break_here_execer`. Dependencies are HIP runtime, `rocm-test-utils.h`, and test-provided macros `FORK`/`EXECEE`; the study point is runtime state across fork/exec boundaries.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/fork-exec-non-gpu-to-gpu-execee.cpp`
GPU execee for the inverse fork/exec scenario: launches `kernel` calling `break_here_execee` and synchronizes with `CHECK`. It is intentionally minimal because the interesting behavior is process transition, not kernel logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/fork-exec-non-gpu-to-gpu-execer.cpp`
Non-GPU parent process that `FORK`s, breaks in the parent, and `execl`s the GPU execee in the child. Dependencies are POSIX process APIs and externally defined macros; the integration role is testing debugger transitions from ordinary CPU process to HIP-enabled execee.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/interrupt-twice.cpp`
GPU hang test: device `loop()` sleeps forever with `__builtin_amdgcn_s_sleep`, `kern` invokes it, and host arms `gdb_watchdog(30)` before synchronizing. The explicit watchdog dependency is the important configuration, making repeated interrupt handling safe for the testsuite.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/mi-attach.cpp`
Another intentionally hanging HIP kernel (`kern`) with a 30-second watchdog, designed for MI attach workflows against a live GPU process. There is no complex data state; the key behavior is a stable long-running dispatch.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/multi-inferior-gpu.cpp`
Spawns one child process per detected GPU: parent uses `hipGetDeviceCount`, forks/execs self with a device index argument, and children call `hipSetDevice`, launch `kern`, and synchronize. Important symbols are `parent`, `child`, and the use of `CHECK`; the main study point is multi-inferior GPU runtime separation across processes.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/precise-memory-exec.c`
CPU-side exec transition test: first invocation `execl`s itself with an extra argument, second invocation calls `second()`. It is used alongside precise-memory GPU tests to validate debugger state across exec rather than GPU semantics.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/precise-memory-fork.c`
CPU-side fork transition test with separate `parent()` and `child()` marker functions. It is intentionally tiny and exists to probe debugger/process state handling around `fork`.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/precise-memory-warning-sigsegv.cpp`
HIP kernel intentionally dereferences `nullptr` to generate a device fault, then host synchronizes through `CHECK`. Its role is warning/diagnostic behavior around precise-memory and GPU SIGSEGV-like faults.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/precise-memory-warning-watchpoint.cpp`
GPU watchpoint-warning test: allocates `global_ptr`, zeros it, launches a kernel that increments it 1000 times, then synchronizes and frees. The breakpoint comment before launch is the debugger anchor; dependencies are HIP allocation/memset APIs and `CHECK`.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/precise-memory.cpp`
Low-level precise-memory test using inline AMDGCN asm to load from address 0 and then execute `s_nop 0`, with comments explaining expected fault attribution with and without precise memory. The important detail is the raw `s_mov_b64`/`s_load_dword` sequence rather than any C++ logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/rocm-test-utils.h`
Shared ROCm test utility header defining `CHECK(cmd)` for HIP error checking and `WAIT_MEM` for architecture-dependent memory completion barriers. It is ABI/tooling relevant because many tests depend on these macros for deterministic synchronization and readable failure reporting.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/simple.cpp`
Basic HIP smoke test identical in shape to `displaced-stepping.cpp`: allocate device int, launch one-item addition kernel, copy result back, print/assert `3`. It is the simplest end-to-end GPU debugging target in this subset.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/watchpoint-at-end-of-shader.cpp`
Kernel `set_val` writes one integer; host allocates device memory, performs an initializing dispatch, then a second dispatch at a marked line before syncing. Purpose is to catch watchpoint handling when the watched write occurs near kernel termination.

## `sources/binutils-gdb/gdb/testsuite/gdb.rocm/watchpoint-basic.cpp`
Richer GPU watchpoint test where `kernel` alternates writes to `*val1` and `*val2` with `WAIT_MEM` barriers and then spins with many sleeps to avoid end-of-kernel misses. Host-side globals `global_ptr1`, `global_ptr2`, and `host_global` let tests compare device and host watchpoints across two launches.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/completion.rs`
Tiny Rust program parsing `"4"` into `u8` and printing it, with a breakpoint on the `println!`. It exists to provide a simple Rust symbol/value environment for completion tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/dwindex.rs`
Minimal Rust crate with dead-code allowances and empty `main`. Its main purpose is likely generating Rust DWARF/index data with little runtime noise.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/finish.rs`
Rust reverse/finish-style target with enum `MyResult` and function `return_some()` returning `MyResult::Some(97)` at a marked breakpoint. The test concentrates on Rust enum return-value handling and call completion.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/fnfield.rs`
Exercises method-vs-field-name ambiguity: `Foo` has field `f: fn() -> i32` and methods `f(&self)`/`g(&self)`, and `main` calls both `foo.f()` and `(foo.f)()`. This is useful for expression parsing, member lookup, and callable-field inspection in Rust debug info.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/generics.rs`
Rust generic/inferior-call test using `#[repr(C)]` tuple struct `Hold<T>` and `extern "C"` generic `identity<T>` to coerce C-like calling conventions. `main` instantiates several monomorphizations and nested generic values, making it a compact study case for Rust generics in symbols and values.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/main.rs`
Simple nested-function test: `nested` is defined inside `main` and forwards to `global_fn`, which holds the breakpoint. The file mainly checks symbol naming and stepping around nested Rust functions.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/methods.rs`
Dense Rust methods/traits test featuring trait `Whatever`, `HasMethods` with `repr(C)` and `extern "C" fn take`, plus enums with value/mut/take methods. Comments explicitly explain ABI motivation on i686, so this file is especially useful for studying debugger inferior calls, method resolution, and enum method dispatch.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/modules.rs`
Namespace-resolution stress test with nested modules, repeated type names (`Type` at many scopes), a `#[no_mangle]` static `TWENTY_THREE`, generic wrappers, and calls using `self`, `super`, and absolute `::` paths. The breakpoint sits inside the deepest module to exercise path lookup and shadowing rules.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/onetwoeight.rs`
Minimal Rust integer-width test defining very large `u128`/`i128` values and a mask before breaking. It exists to verify 128-bit value parsing, printing, and arithmetic display in GDB.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/pp.py`
Python pretty-printer for Rust test `pp.rs`, appending `lookup_function` to `gdb.pretty_printers` and formatting `pp::Inner` as `x(<value>)`. Integration is direct and simple; risk is reliance on exact Rust-generated type tag spelling.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/pp.rs`
Rust pretty-printer inferior with nested `Outer(Inner)` and a breakpoint after printing `outer.0.x`. Its only real purpose is to expose type `pp::Inner` for the companion Python pretty-printer.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/rawids.rs`
Tests Rust raw identifiers by defining `r#if` and printing `r#if` plus `r#thread`. This is narrowly about parser/name-resolution support for identifiers that would otherwise collide with keywords.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/rust-style.rs`
Defines enum `EnumType` with tuple and struct variants, then instantiates `EnumType::Two`. The breakpoint after `println!` makes it a compact target for Rust-style enum/variant formatting and field naming.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/simple.rs`
Broad Rust value-shape corpus covering structs, tuple structs, many enums including niche-optimized cases, arrays, slices, strings, boxes, units, empty enums, generic recursive structs, and more. It is the main “simple” Rust data inspection target; the study note is breadth over behavior, with many locals intentionally live at one breakpoint.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/traits.rs`
Creates trait `T`, implements it for `f64` and `u8`, then forms trait-object references `&T`. Purpose is to inspect Rust trait objects / fat pointers and their debug representation at a simple breakpoint.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/unicode.rs`
Rust identifier test using non-ASCII names (`𝕯`, `cç`) under `#![allow(uncommon_codepoints)]`. It is mainly about symbol lookup, printing, and parser support for Unicode identifiers.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/union.rs`
Tests Rust union debug support with private/public unions `Union` and `Union2`. The values are simple, so the interesting part is type/layout/field access semantics rather than runtime behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/unsized.rs`
Unsized-type test using `struct V<T: ?Sized>` and coercions from `Box<V<[u8;3]>>` to `Box<V<[u8]>>` and from boxed arrays to boxed slices. It is useful for studying fat-pointer metadata and DST layout in Rust debug info.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/unsized2.rs`
More advanced unsized-struct test with `MaybeUnsizedStruct<T: ?Sized>` and nested unsized coercions, including a final-field-only unsized struct variant. `main` keeps both sized and unsized references live, making it good for inspecting metadata-bearing references and nested DST composition.

## `sources/binutils-gdb/gdb/testsuite/gdb.rust/watch.rs`
Tiny Rust watchpoint target where mutable `y` is incremented twice after a marked breakpoint. It is intentionally minimal so watchpoint behavior is not obscured by language complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/attach-flag.c`
Pthread-based attach target that creates 10 threads synchronized on a barrier, then waits/joins. The important configuration is `alarm(60)` to prevent hangs; integration role is remote attach behavior in a multi-threaded stopped-ish program.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/build-id-seqno.c`
Minimal executable returning 0 for remote/build-id sequence-number tests. No internal complexity; it exists as protocol/build artifact input.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/connect-stopped-target.c`
Trivial `main` used when testing connecting to an already-stopped target. The file’s utility is purely as a minimal symbol-bearing executable.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/connect-with-no-symbol-file.c`
Minimal `main(argc, argv)` target for connection tests where GDB initially lacks a symbol file. It provides only enough process identity to exercise server-side connection logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/connect-without-multi-process.c`
Another trivial remote target, specifically for servers lacking multiprocess support. No noteworthy symbols beyond `main`.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/exit-multiple-threads.c`
Complex pthread test for remote exit/signal handling with many threads, a shared `counter`, mutex-protected helpers, and two compile-time modes: `DO_EXIT_TEST` and `DO_SIGNAL_TEST`. Important symbols are `breakpt`, `thread_worker_*`, and `global_pid`; risk is deliberate long waits and mode-dependent behavior controlled entirely by build defines.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/ext-attach.c`
Standalone process intended to be started outside GDB and later attached, looping with `sleep(1)` for up to 120 seconds. Its role is pure attach timing/liveness, with no other state.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/extended-remote-restart.c`
Fork-based extended-remote restart target where parent and child both hit `breakpt()` and then sleep forever. This gives GDB a stable multiprocess remote target for restart and process-selection behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.server/fetch-exec-and-args.c`
Server-side duplicate of the replay args test: exposes `argc`/`argv`, marks a breakpoint via `global_counter = 0`, then nulls the arguments. Integration is remote fetching of exec path and arguments early in process lifetime.
