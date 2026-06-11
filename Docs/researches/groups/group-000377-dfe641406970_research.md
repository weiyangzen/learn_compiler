## `sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn-i386.s`
Handwritten/generated 32-bit i386 fixture for unwinder testing: it defines `foo` and `bar` plus full DWARF sections, line tables, and CFI. Important details are the frame setup/teardown instructions and the intentionally commented-out CFA reset directives after `popl %ebp`/`leave`, which makes this useful for per-instruction unwind edge cases. It integrates as the non-C companion to `unwind-on-each-insn.c`; main risk is that the test depends on exact ABI, CFI, and compiler-version-shaped debug metadata.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn.c`
Minimal driver that declares external `foo`/`bar` and calls both from `main`. Its role is to supply a normal C entry point while the interesting unwind behavior lives in separately linked assembly. Risk is low in the C itself; study focus should be the cross-file linkage contract and call order.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unwindonsignal.c`
Signal-handling support program for unwind-on-signal tests. Key symbols are `gen_signal`, which sends `SIGABRT` to `getpid()`, and `stop_here`, a stable breakpoint site after resetting the signal mask with `sigprocmask(SIG_SETMASK, ...)`. It depends on POSIX signal APIs and integrates by letting GDB stop, hand-call `gen_signal`, and inspect post-signal unwinding; risk is platform variability around signal masks and delivery.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/user-namespace-attach.c`
Attach target that prints its PID, sets `alarm(60)`, and spins in a `while (spin_p)` loop. `volatile int spin_p` is the debugger-controlled latch, so the file is designed for external attach and resume rather than internal logic. Dependencies are standard libc/POSIX calls; risk is timing-sensitive attach behavior and reliance on stdout PID parsing.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/utf8-identifiers.c`
Debugger-lookup fixture for UTF-8 identifiers encoded with universal character names in macros like `FUNCAO1`, `MY_FUNCAO`, and `NUM_EUROS`. It exercises Unicode in function names, globals, and struct fields without depending on literal source-file glyph spelling beyond comments and the UTF-8 coding cookie. Integration role is symbol lookup/expression parsing; main risk is compiler/debugger differences in emitting or normalizing non-ASCII identifiers.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/valgrind-bt.c`
Tiny backtrace/error-generation program that `malloc`s, `free`s, and then double-frees the same pointer. The only interesting symbol is `main`; behavior is intentionally invalid to trigger Valgrind-visible failure state for GDB integration. Risk is environment dependence on allocator/Valgrind diagnostics, not program logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/valgrind-disp-step.c`
Deterministic stepping target: `main` calls trivial `foo()` five times with source comments marking stop points. There are no dependencies beyond plain C, and the repeated identical calls make it useful for display/step synchronization under Valgrind. Risk is low; study note is that source comments are the actual test anchors.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/valgrind-infcall-2.c`
A simple long-lived inferior-call target that just `sleep(60)`s in `main`. It exists to provide a stable paused process under Valgrind while GDB performs inferior calls or attach-like actions. The only dependency is `unistd.h`; risk is timeout sensitivity.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/valgrind-infcall.c`
Combines an inferior-call target (`gdb_test_infcall`) with a deliberate double-free. `static volatile int infcall_var` makes repeated debugger-invoked calls observable, while the allocator misuse creates a Valgrind-managed error context afterward. Integration role is testing GDB calls into the inferior under Valgrind; risk is that invalid-memory behavior after the call may dominate control flow.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/value-double-free.c`
Despite the name, this file is about watchpoint/value timing: `volatile int var` is written twice so the second store can be reliably observed even if the first exact instruction stop is missed. `empty()` is just extra symbol surface. Integration role is debugger watchpoint behavior; the main study note is the explicit PR-38 workaround comment.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/value-history-unavailable.c`
Defines a large global aggregate `a` with three 1024-byte arrays, only the first partially initialized via `{ {-1} }`. `main` does nothing, so the file’s value is purely in emitted type/data layout for debugger history/unavailable-value tests. Risk is low; focus on object size, partial initialization, and global symbol presence.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/varargs.c`
Rich varargs fixture with integer, double, and optional complex-number paths under `TEST_COMPLEX`; it also includes `unbuffer_output.c` to stabilize stdout. Important symbols are `find_max1`, `find_max2`, `find_max_double`, the many global argument/result variables, and the complex helpers using `va_arg` over `_Complex` and struct types. It integrates as a debugger-call and argument-passing testbed; risks are ABI sensitivity for varargs, floating/complex conventions, and the compile-time `TEST_COMPLEX`/`TEST_NOCLONE` style variation.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vdso-warning.c`
Trivial `main` returning 0, used as a clean inferior when the test harness is really probing vDSO-related debugger warnings rather than program semantics. There are no dependencies or meaningful runtime symbols beyond `main`. Study note: the emptiness is deliberate isolation.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vfork-follow-parent.c`
Parent/child control-flow fixture around `vfork()` with two compile-time modes: `TEST_EXEC` builds and `execlp`s `vforked-prog`, while `TEST_EXIT` makes the child `_exit(0)`. `unblock_parent` and `break_parent()` give the harness a way to delay the parent until after child-exit processing, which is the core ordering issue under test. Dependencies are POSIX process APIs and `PATH_MAX`; main risks are mode-dependent behavior and `vfork`’s strict parent/child constraints.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vforked-prog.c`
Simple executable launched by the `TEST_EXEC` path of `vfork-follow-parent.c`. It creates a `const char *volatile s` string and returns, giving GDB a predictable post-`exec` symbol/value target. Risk is minimal; the `volatile` qualifier is the relevant study note because it discourages aggressive optimization-away.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-datatypes.c`
VLA coverage fixture that allocates many VLA types in `vla_factory(int n)`, fills them, then records multiple `sizeof` results. Important symbols are `struct foo`, typedef `BAR`, the per-type VLA locals, and the `/* vlas_filled */` and `/* break_end_of_vla_factory */` markers. Integration role is debugger inspection of dynamic array types and sizes; risks are optimization or scope-sensitive loss of locals.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-optimized-out.c`
Small VLA-on-stack test with `f1(int i)` marked `noinline` and optionally `ATTRIBUTE_NOCLONE` via included `attributes.h`. The inline asm in `main` preserves `i` in a less-optimizable way before calling `f1`, making it useful when testing optimized-out VLA bounds/locals. Dependencies are the attribute header and compile-time `NOCLONE`; risk is toolchain-dependent optimization behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-ptr.c`
Exercises VLA decay and parameter typing: `foo(int n, int vla_ptr[n])` receives a true VLA parameter, while `bar(int *vla_ptr)` receives the decayed form. `vla_func` also creates a VLA typedef and passes both arrays through marked breakpoint sites. Integration role is debugger type rendering and pointer/value inspection for VLA-related parameters; risk is mostly around debug info fidelity.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-sideeffect.c`
Defines one-dimensional and two-dimensional VLAs whose extents depend on runtime `n`, fills them, then stops at `/* vla-filled */`. Its purpose is to let GDB inspect VLA expressions without re-triggering side effects from size expressions. Dependencies are just `<stddef.h>` and VLA-capable C; study note is that `n`, `i`, and `j` are reset to zero before the breakpoint for predictable state.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-struct-fields.c`
Advanced VLA debug-info fixture covering VLA members inside structs, typedef’d structs, unions, and nested aggregate members. Important symbols are local types `vla_struct`, `inner_vla_struct`, `vla_struct_typedef_struct_member`, `vla_union`, and the size locals captured near `/* vlas_filled */`. Integration role is testing GDB’s reconstruction of dynamic member types and avoiding prior assertion failures; risk is heavy dependence on compiler DWARF quality for local dynamic types.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-stub-define.c`
Defines the previously incomplete `struct dynamic_struct` with a zero-length array member `dynamic_field[0]`, plus a global instance. Its only role is to provide the completing definition for tests that compare stub/incomplete and complete aggregate types across translation units. Risk is ABI/compiler-extension sensitivity because zero-length arrays are non-standard GNU-style layout.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/vla-stub.c`
Creates an incomplete-type scenario by forward-declaring `struct dynamic_struct` and embedding only a pointer to it in `struct local_struct`. It also defines `struct static_struct` and a global `local_struct` object, giving GDB both complete and incomplete type references to inspect. Integration role is cross-TU type-stub resolution; risk is low but it depends on linkage with `vla-stub-define.c`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-before-fork.c`
Minimal fork/watchpoint target where `volatile int global_var` is changed before `fork()`. This isolates debugger behavior when a watchpoint is armed before process duplication. Dependencies are POSIX `fork`; the main study point is parent/child duplication of watched state.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-bitfields.c`
Bitfield-heavy global `struct foo q` with signed/unsigned fields of varied widths, then many increments/decrements in `main`. It exists to probe watchpoint handling and value decoding on packed bitfield writes, especially signed underflow like `q.g = -7` and `q.h = -8`. Risk is ABI/layout dependence across targets and compilers.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-cond-infcall.c`
Tiny conditional-watchpoint target with `volatile int var`, helper `return_1()`, and two increments marked `watchpoint-stop` and `break-at-exit`. Integration role is testing a watchpoint condition that may trigger inferior calls during watchpoint evaluation. Risk is not in the program itself but in debugger reentrancy around the condition.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-cond.c`
Infinite-loop watchpoint driver featuring `global`, `global2`, `func`, and `func2`. It first mutates state outside the loop, then repeatedly calls `func(&q)`, giving the harness changing locals and globals for conditional watch expressions. Risk is intentional nontermination, so the test depends on debugger control rather than program exit.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-non-mem.c`
Three consecutive increments of `global` in `main` provide a simple non-memory-expression watchpoint baseline. There are no helper functions or platform dependencies. Study note: this is intentionally sparse so the debugger expression machinery, not source complexity, is under test.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-read.c`
Infinite loop alternating a read from `volatile int global` and a write back, with explicit `/* read line */` and `/* write line */` anchors. It supports read-watchpoint or access-watchpoint testing where the debugger must distinguish reads from writes. Risk is high runtime churn; the test relies on debugger interruption.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch-vfork.c`
`vfork()` watchpoint target where the parent stores `global = &pid` and the child `_exit(0)`. The shared-address-space semantics of `vfork` make this a stricter case than `fork` for watchpoint reinsertion and event ordering. Dependencies are POSIX; risk is platform-specific `vfork` behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch_thread_num.c`
Large pthread stress fixture with 15 threads, two barriers, a shared counter, and an endless post-join sleep in `main`. Key symbols are `shared_var`, `thread_function`, `loop`, and the barriers that synchronize startup so GDB can map watchpoint hits to thread numbers. Integration role is multithreaded watchpoint attribution; risks are scheduler timing and intentionally live-locking worker threads.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-adjacent.c`
Parameterized adjacent-field watchpoint test using macro `VAR_TYPE`, an `aligned(8)` wrapper, and `assert`s that force `a` and `b` to share the same 8-byte watch region. `writer` only writes fields, `reader` only reads them, and `main` breaks after `reader()` for read-watch testing. Dependencies include `stdint.h`, `assert.h`, and a harness-provided `VAR_TYPE`; risk is layout sensitivity if the macro type changes assumptions.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-cond-gone-stripped.c`
Single helper `jumper(void (*)(void))` that indirect-calls its argument. It is meant to be built stripped or paired with another object so that conditional watchpoint state can outlive symbol visibility changes. Study focus is the indirect-call boundary, not the code body.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-cond-gone.c`
Pairs with the stripped helper above: `main` calls `jumper(func)`, and `func` mutates a local `volatile int c` with a marked `watchpoint-here` assignment. Integration role is testing a watchpoint condition when code/symbol provenance changes across objects. Risk is scope disappearance of the watched local after indirect control transfer.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-delete.c`
Simple local-variable watch/delete fixture: `func` creates `volatile int x`, increments it at `/* break-here */`, then increments again. It provides a stable point to create and then delete a watchpoint while the variable is still in scope. Risk is minimal.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-hw-attach.c`
Attach-time hardware-watchpoint target with two `volatile` globals: `should_continue` gates forward progress, `watched_variable` is later written to trigger the watchpoint. `main` waits up to ~100 seconds for the debugger, then writes and prints the watched value. Dependencies are PID/process APIs and stdout; risk is attach timing and external synchronization.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-hw-hit-once.c`
Hardware-watchpoint regression target where `dummy` reads `watchee` once between “stub” lines. The comments explain why extra source lines are needed: GDB must not confuse already-current line PCs with new watchpoint hits or final-exit stops. Study note is the source-line choreography rather than the actual computation.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-hw.c`
Bare minimum hardware-watchpoint symbol carrier: global `int watchee` plus empty `main`. It exists so the harness can place a hardware watchpoint on a simple data object without runtime noise. No risks beyond toolchain symbol retention.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-reuse-slot.c`
Alignment-sensitive buffer fixture with `union aligned_buf buf` and a long single-line `for` loop marked `/* stepi line */`. The aligned `unsigned long long` member forces predictable watchpoint-slot alignment, while the single source line makes stepping/reuse behavior easier to reason about. Risk is target-specific hardware slot semantics, not C logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-running.c`
Long-running loop increments `uint64_t global_var` after `usleep(MS_USLEEP)`, timing out after 30 seconds. Constants `MS_USLEEP` and `INCREMENTS_PER_SEC` encode assumptions used by the harness to arm or inspect a watchpoint while the inferior keeps running. Dependencies are `unistd.h` and `stdint.h`; risk is timing drift on slow or loaded systems.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-solib-shr.c`
Shared-library side of a watchpoint test: global `int g` and exported `foo(int i)` storing into it. It is meant to be loaded dynamically by another test so GDB can watch data touched inside a solib. ABI-wise, the global/exported symbol pair is the whole point.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-solib.c`
Loader executable for the shared-library watchpoint test. `open_shlib()` uses `dlopen`/`dlsym` (or Win32 equivalents via macros) to resolve `foo`, invoke it twice, then `dlclose`; `SHLIB_NAME` must be provided by the harness. Risks are platform-specific dynamic loader APIs and error-text differences.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-stops-at-right-insn.c`
Two calls to `set_global(int)` write a `volatile int global`, giving a clean function-call boundary around watched writes. The point is to confirm GDB reports the stop at the exact triggering instruction/call site rather than late. Study note: `volatile` reduces store elision/reordering risk.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint-unaligned.c`
Comprehensive unaligned-access fixture with a packed-ish `data` aggregate, runtime `size`/`offset` selectors, and helper routines for 16-byte-ish paired accesses (`write_size8twice`, `read_size8twice`), including AArch64 `stp`/`ldp` inline asm. It tests watchpoints across different widths and alignments, plus architecture-specific multiword instructions; the dummy `volatile_dummy` store resolves breakpoint/watchpoint ambiguity. Risks are substantial: target-specific inline asm, endianness/layout assumptions, and harness control of `size`/`offset`.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoint.c`
Large legacy watchpoint exercise file covering globals, struct fields through pointers, locals/statics, recursion, buffer accesses, pointer changes, and helper markers (`marker1`..`marker6`). Important symbols include `ptr1->val` scenarios, `func2`/`func3`/`func4`/`func5`/`func6`/`func7`, and comments explaining why marker functions exist to stabilize breakpoint placement and line ownership. Integration role is broad watchpoint regression coverage; risk is complexity, especially around scope changes and same-line multiple side effects.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watchpoints.c`
Smaller sibling to `watchpoint.c`, focused on multiple watchpoints that are added and removed in differing orders while loop variables change. `count`, `ival1`..`ival4` are repeatedly updated inside and outside a loop, providing predictable state transitions. It integrates as a slot-reuse/deletion regression target; risk is low.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/wchar.c`
Wide-character testbed with scalar `wchar_t` values, wide strings, mixed arrays, and a dynamically built repeated string using `wcscat`. `do_nothing(wchar_t *)` gives stable argument-inspection points starting at `/* START */`. Dependencies are `<wchar.h>` and libc wide-string functions; risk is `wchar_t` width/encoding variation across platforms.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/weaklib1.c`
Defines weak symbol `bar()` that prints `"bar in u1"`. It is meant to be linked with another object that defines a strong `bar`, so GDB can inspect weak/strong symbol resolution. Study note: the `__attribute__((weak))` is the core feature.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/weaklib2.c`
Defines `foo()` calling `bar()`, plus a strong `bar()` printing `"bar in u2"`. Used with `weaklib1.c`, it creates an override scenario where the strong definition should win. Integration role is symbol binding/debug lookup across weak and strong functions.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/whatis-ptype-typedefs.c`
Dedicated typedef surface for `whatis`/`ptype`, using macro `DEF(base)` to generate a typedef variable, a typedef-of-typedef, and a second variable for many categories: scalars, enums, structs, unions, arrays, wrappers, function pointers, and C++ method pointers under `__cplusplus`. It integrates purely through emitted type graphs and symbol names. Main risk is language-mode dependence: the C++ namespace/member-pointer part only exists in C++ builds.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/whatis.c`
Broad older `whatis` fixture containing nearly every basic/derived C type: scalars, arrays, pointers, typedef’d pointers, structs, unions, enums, functions, nested structs/unions, and linked-function-pointer members. `main` assigns or references many symbols specifically to prevent linker dead stripping. Integration role is type-printing regression coverage; risk is mostly conditional `NO_LONG_LONG` variation.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/with-mf-inc.c`
One half of a multi-file “with” expression test. It defines `xxx1`, `struct S`, global `g_s`, and exported `inc()` mutating `g_s.a`, letting GDB evaluate “with” across TU boundaries. Risk is minimal; the duplicate semicolon in `g_s.a++;` is harmless noise.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/with-mf-main.c`
Driver for the multi-file “with” test: it declares `extern void inc(void)` and calls it from `main`. All interesting state lives in `with-mf-inc.c`; this file’s role is to force cross-object linkage. Study note: this split contrasts with the single-file variant below.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/with.c`
Single-file variant of the same `struct S`/`g_s` scenario, except `inc()` is `static`. It gives the debugger the same object graph without cross-TU symbol lookup. Useful for comparing single-object and multi-object expression resolution behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/write_mem.c`
Infinite `while (1);` loop with a dead `return 0;` afterward. This is a pure live-process target for memory-write tests where the harness needs an attached/running inferior but not meaningful program behavior. Risk is intentional nontermination.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/wrong_frame_bt_full-main.c`
Main side of a two-file backtrace/full-frame test. It creates a VLA `my_table[my_table_size]` derived from global `dyn_arr_size`, fills it, then calls `opaque_routine()`. Integration role is to expose dynamic local arrays in one frame while another translation unit provides the callee; risk is frame-selection/debug-info sensitivity around VLAs.

## `sources/binutils-gdb/gdb/testsuite/gdb.base/wrong_frame_bt_full-opaque.c`
Defines `opaque_routine()` as a no-op in a separate TU. Its purpose is to create a simple callee frame so GDB can inspect the caller’s locals/backtrace formatting from the “wrong” frame. No dependencies or runtime risks.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/data.c`
Very small branch-trace data-flow test. `test()` increments static local `loc` and adds it into static global `glob`, with comments `test.1`..`main.4` serving as trace anchors. Integration role is instruction/function history around static data updates; risk is low.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/dlopen-dso.c`
Shared object for btrace dlopen testing, exporting `answer()` that returns 42. Its role is to be loaded by `dlopen.c` so traced execution crosses shared-library boundaries. ABI surface is intentionally just one function.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/dlopen.c`
Dynamic-loader trace test that opens `DSO_NAME`, resolves `answer`, calls it, closes the DSO, and returns the answer. Dependencies are `dlfcn.h`, `assert.h`, and a harness-defined `DSO_NAME`. Integration role is btrace across `dlopen`/`dlsym` and solib calls; risk is loader availability and symbol-resolution timing.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/enable-new-thread.c`
Simple pthread creation/join case where thread function `test` returns at `/* bp.1 */`. It exists to verify branch tracing can be enabled for a newly created thread. Dependencies are pthreads; risk is minimal.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/enable-running.c`
Concurrent tracing stress case spawning three worker threads plus running `test(NULL)` in `main`. `test` repeatedly sleeps so GDB has time to enable tracing while threads are already alive. Risk is timing/scheduling dependent, but the long sleeps intentionally widen the window.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/enable.c`
Null program for basic enable/disable branch-trace plumbing. `main` immediately returns, so any observed behavior comes from the debugger/backend, not user code. No special risks.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/event-tracing-gap.c`
Two-function fixture for event-gap handling: `square(int)` computes `num*num` at `bp1`, and `main` calls it then returns at `bp2`. It supplies a tiny call/return trace with a local assignment in between, useful when the harness injects or inspects event gaps. Risk is low.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/exception.cc`
C++ exception-flow test where `bad()` throws, `bar()` and `foo()` propagate, and `test()` catches `...`. `main` calls `test()` twice with breakpoints after the second call and at return, giving branch tracing a chance to capture both exceptional and normal control flow. Dependencies are C++ EH runtime; risk is compiler/runtime-specific trace details.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/function_call_history.c`
Call-history fixture with trivial `inc(int)` and recursive `fib(int)`. `main` accumulates values in a loop, then does `fib(3)` before hitting marked breakpoints, producing a short but nested call tree for btrace inspection. Risk is low; note that `j` is not explicitly initialized before accumulation, so the numerical result is not meaningful, only the call structure is.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/i386-ptwrite.S`
Generated 32-bit assembly for PTWRITE tracing. It contains `ptwrite1`, `ptwrite2`, and `main`, each with CFI and rich DWARF including inlined `_ptwrite32` call metadata from `<immintrin.h>`, compiled with `-m32 -mptwrite`. Integration role is architecture-specific validation of PTWRITE decoding and inline-origin debug info; risk is exact dependence on Intel PT-capable toolchains and compiler-emitted DWARF forms.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/i686-record_goto.S`
Generated i686 assembly counterpart to `record_goto.c`, preserving straightforward call nesting among `fun1`..`fun4` and `main` plus DWARF call-site attributes. It is useful when the test needs exact assembly and debug info for 32-bit record-goto behavior rather than whatever the current compiler would emit. Risk is compiler-version-shaped metadata, especially `DW_AT_GNU_all_call_sites` vs tail-call flags.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/i686-tailcall-only.S`
Optimized 32-bit tail-call-only fixture: `bar`, `foo_1`, and `foo` compile into jumps, while `main` calls `foo` and adjusts `%eax`. The DWARF contains `DW_TAG_GNU_call_site` entries with `DW_AT_GNU_tail_call`, which is the real payload for the test. Integration role is validating GDB’s reconstruction of pure tail-call chains; risk is strong coupling to GCC’s optimization/debug conventions.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/i686-tailcall.S`
Smaller 32-bit tail-call fixture where `foo` tail-jumps to `bar`. Like the previous file, the important content is not the machine code alone but the GNU call-site/tail-call DWARF used by btrace. Study note: compare this to the “only” variant to see single-hop vs multi-hop tail-call modeling.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/instruction_history.S`
Handwritten assembly loop for instruction-history tests. `loop` initializes `%eax`, decrements it in a branch loop, and returns at `bp.2`, giving a deterministic instruction sequence with a taken backward jump. No external dependencies; risk is architecture specificity.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/instruction_history.c`
Minimal C driver that declares external `loop()` from the assembly companion and calls it. Its purpose is just to supply a normal `main` symbol and source container for the instruction-history fixture. Study focus belongs in the `.S` file.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/multi-inferior.c`
Null inferior for multi-inferior branch-trace tests. It returns immediately, so the harness can create/manipulate multiple inferiors without program-side noise. No risks beyond needing a distinct executable image.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/multi-thread-step.c`
Two-thread stepping/trace fixture using a barrier so both the main thread and spawned thread execute the same `test` function in lockstep. `global = 42` is written at `bp.1` and `bp.2`, then `main` ends at `bp.3`, giving the harness clear cross-thread stepping checkpoints. Risk is scheduler/barrier dependence, though the barrier largely controls it.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/non-stop.c`
Non-stop-mode trace target with a worker thread and the main thread both running `test`, which loops ten times adding to `global`. The comments `bp.1`, `loop`, and `bp.2`/`bp.3` define control points for observing trace collection while not all threads are stopped together. Dependencies are pthreads; risk is concurrent interleaving.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/null-deref.c`
Crash-oriented fixture: `main` sets `int *b = NULL` and dereferences it at `/* BP1. */`. It is useful for tracing up to a faulting instruction and inspecting pre-crash history. Risk is intentional segmentation fault.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/ptwrite.c`
Portable C source for PTWRITE tests, calling intrinsic `_ptwrite32` in `ptwrite1` and `ptwrite2`, then invoking both from `main`. It depends on `<immintrin.h>` and a compiler/target supporting `-mptwrite`. Integration role is the source baseline for the generated x86/x86_64 assembly fixtures.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/reconnect.c`
Trivial reconnect target with empty `main`. It exists so the branch-trace harness can focus on reconnect/session-lifecycle behavior instead of program complexity. No special risks.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/record_goto.c`
Straightforward nested-call program with `fun1`..`fun4` and labeled comments `funX.Y`/`main.Y` that define trace checkpoints. It builds a simple static call tree so GDB can test “record goto” and call-history navigation on source-labeled sites. Risk is low.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/rn-dl-bind.c`
Dynamic-linker interaction trace that calls `strtoul("42", NULL, 10)` in `test()`. It gives the harness a predictable PLT/libc call that may involve runtime binding, then returns through `main`. Dependencies are libc conversion routines; risk is platform/linker binding differences.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/segv.c`
Another crash-oriented branch-trace target: `test()` calls through uninitialized function pointer `fun`, causing fault on indirect call. This isolates call-site tracing into a failing indirect branch rather than a null data dereference. Study note: the interesting event is the invalid call instruction itself.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/tailcall-only.c`
C source that encourages a multi-hop tail-call chain via `bar_1 -> bar -> foo_1 -> foo`, all `noinline`. `main` stores `answer = foo(); answer += 1;`, so the trace should preserve tail-call semantics instead of normal frames. Risk is optimization-dependent, which is why assembly snapshots also exist.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/tailcall.c`
Simpler C tail-call source where `foo()` returns `bar()`. Its role is the baseline single-tail-call case for btrace, mirrored by generated assembly. Dependencies are none; risk is again compiler optimization fidelity.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/tsx.c`
C driver that declares external `test()` and calls it, relying on the assembly companion to execute TSX instructions. It provides a normal entry point for debugger tracing of transactional memory instructions. Study note: all TSX semantics live in the `.S` file.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/unknown_functions.c`
Small call-chain target where `test()` calls forward-declared static `foo()`, which calls static `bar()`. Repeating `test()` twice in `main` creates repeated call history and lets GDB reason about static/non-exported functions that may appear “unknown” in some trace backends. Risk is low.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/vdso.c`
Calls `gettimeofday(&tv, 0)` then returns. This forces execution into libc/vDSO paths so the branch-trace layer can observe or filter vDSO execution. Dependency is `<sys/time.h>`; risk is platform-specific implementation choice between kernel/vDSO/libc.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86-tsx.S`
Handwritten x86 TSX fixture: `test` executes `xbegin`, then either `xend` and return 0 or jumps to handler and returns 1. It is the actual transactional-memory instruction source used by `tsx.c`. Risks are CPU feature availability and assembler support for TSX mnemonics.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86_64-ptwrite.S`
64-bit generated PTWRITE assembly equivalent of the i386 version, with `%edi` parameter passing and 8-byte DWARF addresses. It again embeds inline-origin info for `_ptwrite32`, making it valuable for debugger tests around instruction tracing plus debug-info attribution. Risk is tight coupling to x86_64 SysV ABI and GCC-generated DWARF.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86_64-record_goto.S`
Generated 64-bit assembly snapshot of `record_goto.c`, including straightforward frame setup and older DWARF v3-style sections. It serves as a frozen ABI/debug-info fixture for record-goto behavior on x86_64. Study note: compared with the i686 variant, the debug format and emitted sections differ noticeably by compiler vintage.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86_64-tailcall-only.S`
64-bit generated multi-hop tail-call fixture with GNU tail-call call-site DIEs and location lists for `answer` in `main`. It is the exact-debug-info counterpart to `tailcall-only.c`, useful when current compiler output must not be trusted to stay stable. Risk is compiler-version-specific DWARF and target-specific optimization.

## `sources/binutils-gdb/gdb/testsuite/gdb.btrace/x86_64-tailcall.S`
64-bit generated single-tail-call fixture. `foo` tail-jumps to `bar`, and the DWARF explicitly marks the call site as a GNU tail call, which is the actual behavior under test. Integration role is compact validation of tail-call history on x86_64.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-constvar.S`
Minimal assembly/debug-info fixture representing a compile-test case for a constant/global variable. The payload is not executable code but a DWARF compile unit describing external variable `constvar` with `DW_AT_const_value`, making it useful to test GDB’s expression compiler against constant debug vars. Risk is that semantics come entirely from handcrafted/generated DWARF, not runtime storage.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-constvar.c`
Single global definition `int constvar = 5;` used as the source baseline for the companion DWARF fixture and compile-expression tests. No runtime logic exists; the emitted symbol and type are the point. Risk is none.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-anonymous.cc`
C++ compile-expression fixture for anonymous enums/unions/structs inside an anonymous namespace, plus nested anonymous members inside class `A`. `main` instantiates `A`, computes across `a.u`, `a.s`, `anon_e`, `anon_u`, and `anon_s`, then stops at the marked expression site. Integration role is debugger compilation and name resolution for anonymous/nested members; risk is compiler-specific anonymous-type naming in debug info.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-array-decay.cc`
Tests array handling in compiled C++ expressions with `int integers[10]`, `const char *strings[10]`, and range-for initialization. `g_string_initializer` gives a stable pointee value for the string array. Study focus is array-to-pointer decay and array indexing in the debugger compiler, not runtime complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-inherit.cc`
Multiple-inheritance compile fixture: `D` derives from `A`, `B`, and `C`, each defining `do_it`. `main` explicitly calls `d.A::do_it`, `d.B::do_it`, and `d.C::do_it` at the breakpoint, exercising base qualification and subobject selection. Risk is ABI-dependent base layout, which is exactly why it matters for compiled expressions.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-member.cc`
Member-access and visibility fixture centered on class `A`, friend `get_values`, typedef `ATYPE`, namespace/anonymous enums, static members, and pointer-to-member `PMI`. `main` sets up `PMI pmi = &A::public_` and returns `a.*pmi + get_values(a)`, so the compiler must resolve public/protected/private/static/member-pointer cases correctly. Risks are access-control handling and anonymous-enum naming in debug info.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-method.cc`
Method-call overload stress test with many `A::get_var` overloads, static methods `get_1`/`get_2`, free overloads of `get_value`, and a pointer-to-member-function `PMF`. `main` exercises calls through object, pointer, const-reference, overloaded literals, and `a->*pmf`, which makes it a strong debugger expression-compiler coverage case. Risk is overload resolution and member-function pointer ABI complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-mod.c`
Special helper defining `_gdb_expr()` under `extern "C"` and bracketing assignments to `globalvar` with `#pragma GCC push_user_expression` / `pop_user_expression`. Its role is to build code fragments suitable for GDB’s compile-and-inject machinery while preserving symbol lookup semantics. Risk is compiler-specific pragma support.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-namespace.cc`
Deep-namespace fixture with `N1::N2::N3::N4::S4`, static namespace and class data, and methods returning member/static state. `main` uses `using namespace` then touches `s4.s4int_` at the breakpoint, making namespace qualification and static-member lookup the core test surface. Risk is namespace debug naming differences.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-nested.cc`
Nested-class fixture where `A::get()` instantiates `A::Inner1` and `A::Inner1::Inner2` and returns both inner `a_` fields. The comment notes that using the nested definition path is important because it exercises a distinct debugger code path. Integration role is compiled-expression access to nested private types; risk is debug-name qualification.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-print.c`
C-side data fixture for C++ compile-print tests: globals `varint`, `vararray`, `vararrayp`, and `varobject`. `main` returns 0, so all value comes from stable global data the debugger can print or manipulate. No special runtime risks.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-virtual.cc`
Virtual dispatch fixture with abstract base `A`, virtual inheritance through `B` and `C`, and diamond-derived `D`. `main` computes using direct calls and `A *ap = &d; ap->doit()/doit2()` at the breakpoint, which tests compiled-expression handling of virtual calls and virtual-base layout. Risk is ABI-specific vtable and vbptr layout, which is the whole target.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus.c`
Large mixed C/C++ compile-expression surface: macros, enums, vector types, forward-declared unions, a complex `struct_type`, globals, shadowed locals, VLAs, classes with virtual bases (`Multiple`, `VirtualOnly`, `VirtualBase`, `Foo`), and a breakpoint at `func_static(0)`. It integrates as a broad regression bed for expression compilation, symbol shadowing, C++ member access, and type conversion. Risks are numerous but intentional: VLA scope, multiple inheritance ABI, anonymous temporaries, and shadowed symbol resolution.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-ifunc.c`
GNU indirect-function fixture: `gnu_ifunc` is declared as `%gnu_indirect_function` via inline asm and resolves to `final`, while `gnu_ifunc_alias` is an alias used from `main`. This tests whether GDB’s compile machinery handles IFUNC symbols and aliases correctly. Risk is ELF/GNU toolchain specificity; it will not be portable outside supporting linkers/loaders.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-mod.c`
C analogue of the C++ user-expression helper: `#pragma GCC user_expression` marks `_gdb_expr()` as debugger-generated code that mutates `globalvar`. Integration role is injected-expression compilation in plain C mode. Risk is again pragma/toolchain support.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-nodebug.c`
Simple object file likely intended to be built without debug info: `func_nodebug(int neg)` returns `-neg`, and global `unresolved = 20` provides a cross-object symbol. Its role is to combine debug and nodebug objects in compile tests. Study note: the source is intentionally plain because the absence of debug info is the feature.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-ops.c`
Expression-ops fixture exposing global `value`, pointer `ptr`, and inline-asm-created global labels `func_label` and `main_label`. The static `func()` and `main()` exist to place those labels into the object for symbol/address expression tests. Risk is assembler/linker dependence on the inline label syntax.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-print.c`
C print-data fixture parallel to the C++ version: globals for scalar, array, pointer-to-array, and struct-object inspection. `main` is empty by design. Integration role is debugger expression printing rather than control flow.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-setjmp-mod.c`
Injected-expression helper using `#pragma GCC user_expression` and a local `jmp_buf` flow in `foo()`: `setjmp` returns 0, `longjmp` re-enters with 2, and then `done = 1`. `_gdb_expr()` just calls `foo()`, making this a compile/inject test for nonlocal jumps. Risks are significant: setjmp/longjmp across generated code can be sensitive to compiler/runtime conventions.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-setjmp.c`
Companion baseline defining `static int done` and empty `main`. Its only purpose is to supply the `done` symbol that the injected helper mutates after `longjmp`. No runtime complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-shlib.c`
Shared-library side of compile-expression testing. It defines `shlibvar` and `shlib_func()` that writes to external `globalvar`, creating a simple cross-DSO symbol and function target. Risk is ordinary shared-library linkage semantics.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-tls.c`
Thread-local storage fixture with `__thread` globals at global, static, and function-local static scope, plus `foo()` calling `pthread_testcancel()` to force pthread linkage. `main` breaks before calling `foo()`, giving GDB a place to compile expressions against TLS symbols. Risks are TLS model/toolchain differences and reliance on pthread linkage.

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile.c`
C-only analogue of the large compile fixture: macros, enums, vector types, complex/boolean fields, shadowed locals, VLA, globals, and a breakpoint before `no_args_or_locals()`. Important symbols include `struct_object`, `union_object`, `globalvar`, `swa`, and many shadowed names (`globalshadow`, `staticshadow`, `externed`, `unresolved`). Integration role is wide expression-compiler coverage in C mode; main risk is correct shadow/scope/type handling rather than runtime behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/abstract-origin.cc`
C++ constructor test where `A::A(int)` creates a static pointer initialized from `new int(i)` and calls `f(problem)` at `break-here`. This is aimed at DWARF abstract-origin handling for constructor parameters and locals. Dependencies are normal C++ allocation; risk is debug-info attribution for inlined/abstract-origin variables.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/ambiguous.cc`
Large inheritance ambiguity fixture covering repeated base members, virtual inheritance, `[[no_unique_address]]` on supported GCC, and many objects initialized in `main`. The key purpose is debugger name lookup for ambiguous fields like `x`/`y` across `A1`, `A2`, `KV`, `LV`, `JVA1V`, etc. Risks are ABI/layout variance and compiler support for `[[no_unique_address]]`, both explicitly handled.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/annota2.cc`
Simple class/member test: `A::foo` mutates `x`, and `main` initializes `a.x`/`a.y` then prints `a.x`. Its value is stable source annotations and a small class method for debugger annotation/printing tests. No notable risks.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/annota3.cc`
Functionally identical to `annota2.cc`, likely used under a different test harness mode or annotation style. It again provides class `A`, method `foo`, and a printed `a.x`. Study note: differences are expected outside the source file.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/anon-ns.cc`
Tiny driver calling external `doit()`, intended to pair with anonymous-namespace-heavy definitions elsewhere. It gives a regular entry point so GDB can resolve and inspect anonymous-namespace symbols across TUs. No internal complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/anon-ns2.cc`
Definition side for anonymous namespace tests: overloaded `doit1`, nested namespace `A`, inner anonymous namespaces, classes `one`, `two`, `three`, and `doit()` invoking all constructors/functions. This generates many anonymous-namespace-qualified symbols and overload sets for GDB name lookup and demangling. Risk is compiler-specific anonymous-namespace naming, but that is the point.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/anon-struct.cc`
Anonymous-struct typedef fixture using class members with constructors/destructors (`C`, `C2`, template `C3<int>`) embedded inside unnamed structs typedef’d to `t`, `t2`, and `t3`. Globals `v`, `X::v2`, and `v3` force instantiation and debug info for anonymous aggregate types with nontrivial members. Risk is template/debug-name rendering.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/anon-union.cc`
Anonymous-union and anonymous-struct-member test. `Foo` contains several anonymous unions, an inner named struct `X`, and overlapping fields like `paper`, `pebble`, and `mux`; `main` writes through different anonymous-member names and also defines a local anonymous union. Integration role is C++ expression/member lookup across anonymous aggregates; risk is compiler-specific member injection rules in debug info.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/arg-reference.cc`
Pass-by-value object fixture with class `Obj`, constructor/destructor, and `foo(Obj arg)` incrementing `arg.var`. `main` constructs `obj` and stops at `/* initialized */`, giving GDB a place to inspect copy semantics and argument representation. Risk is mostly about debug visibility of copy construction, not runtime logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/baseenum.cc`
Enum-in-base lookup fixture with two namespaces: one where `C` inherits `A` twice via `B1`/`B2`, and another namespaced variant where only one base path carries enum `E`. Breakpoints in `C::test` and `N::C::test` exercise whether unqualified `X` resolves correctly through inherited enums. Risk is ambiguity rules differing between inheritance patterns.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/bool.cc`
Minimal bool-value test with `return_true()` and `return_false()`, both called from `main`. It exists so GDB can confirm C++ `bool` printing/evaluation on both truth values. No dependencies or risks.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/break-f-std-string.cc`
Breakpoint-name fixture for `void f(std::string s)`, with compatibility typedef glue for older GCC/libstdc++ C++11 ABI combinations where `std::string` lived only under `std::__cxx11`. The source is about symbol spelling and breakpoint resolution, not runtime behavior. Risk is library ABI/version dependence, which the preprocessor workaround explicitly addresses.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/break-template-cast.cc`
Template-symbol parsing regression: explicit instantiations like `foo<(enum_test)1>()` and potentially `foo<(enum_test)0>()` generate names containing `"<("` inside template args. The test exists to ensure GDB can hash/search such symbols without confusing template syntax with operators. Risk is compiler-dependent mangled/source spellings for enum template arguments.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-locs-2.cc`
Secondary TU for breakpoint-location tests. It includes `breakpoint-locs.h`, defines `N1::bar()` calling inline `C1::baz()`, and exports `N1_bar()` as a C-style wrapper. Integration role is generating multiple breakpoint locations across TUs for the same inlined body. Risk is inline expansion differences.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-locs.cc`
Primary driver for breakpoint-location tests: defines `N1::foo()` calling `C1::baz()`, then `main` calls `N1::foo()` and external `N1_bar()`. Together with the header, this creates multiple call sites to the same always-inline static method. Study focus is how GDB reports and resolves multi-location breakpoints.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-locs.h`
Header-only source of the shared inline target: `N1::C1::baz()` is `always_inline` and does a volatile increment-like operation on local `i`. This is the actual function body whose duplicated inline instances create multiple breakpoint locations in the two `.cc` files. Risk is compiler willingness to honor `always_inline`, though the attribute strongly nudges it.
