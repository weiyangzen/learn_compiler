## `sources/mold/third-party/tbb/test/tbb/test_task_arena.cpp`
- Purpose: large conformance/regression/stress suite for `tbb::task_arena`, `this_task_arena`, observers, isolation, attach semantics, concurrency limits, worker migration, enqueue behavior, move/return-value semantics, and exception propagation.
- Important symbols/config: `ArenaObserver`, `IndexTrackingBody`, `AsynchronousWork`, `TestArenaConcurrencyBody`, `TaskArenaValidator`, `simple_observer`, `arena_handler`; heavy use of `tbb::detail::d1::wait_context`, `wait`, `execute_and_wait`, and `task` shows this test reaches into scheduler internals, not just public API. Compile-time gating via `TBB_USE_EXCEPTIONS`, `EMSCRIPTEN`, `__TBB_PREVIEW_TASK_GROUP_EXTENSIONS`, `__TBB_TCM_TESTING_ENABLED`, `TBB_TEST_LOW_WORKLOAD`.
- Dependencies: TBB headers for arenas, observers, task groups, `parallel_for`, `global_control`, ETS, concurrent containers, spin mutexes/RW mutexes; harness utilities such as `SpinBarrier`, `ConcurrencyTracker`, FP control, CPU time, dummy work, thread-count helpers.
- Integration role: validates subtle scheduler contracts that `mold` inherits through bundled oneTBB, especially slot assignment, worker/external-thread separation, arena attach behavior, isolation boundaries, worker oversubscription, and safe observer/arbitrary functor lifetimes.
- Risks: many tests depend on timing and probabilistic stress (`Sleep`, busy waits, repeated loops, warnings instead of hard failures in some paths); uses non-public `tbb::detail::d1` APIs and debug helpers like `debug_wait_until_empty`, so it is sensitive to internal ABI changes; some tests are intentionally skipped/softened on specific platforms.
- Study notes: useful entry points are `TestConcurrentFunctionality`, `TestAttach`, `TestIsolatedExecute`, `StressTestMixFunctionality`, and `TestDefaultWorkersLimit`; the file doubles as a catalog of scheduler edge cases and historical bug regressions.

## `sources/mold/third-party/tbb/test/tbb/test_task_group.cpp`
- Purpose: validates `tbb::task_group` and optional `isolated_task_group` for thread safety, parallel spawn/wait, cancellation, exception handling, missing-wait diagnostics, move semantics, stack-overflow avoidance, async waiters, task-handle preview behavior, and context isolation.
- Important symbols/config: `SharedGroupBodyImpl`/`SharedGroupBody` for concurrent ownership/wait patterns; Fibonacci task classes for recursive scheduling; `ThrowingTask` plus `LaunchChildrenWithFunctor` for cancellation/exception semantics; `SelfRunner` for self-submission; `accept_task_group_context` namespace for external `task_group_context` behavior. Gated by `TBB_USE_EXCEPTIONS`, `TBB_PREVIEW_ISOLATED_TASK_GROUP`, `__TBB_PREVIEW_TASK_GROUP_EXTENSIONS`, `EMSCRIPTEN`, ASAN.
- Dependencies: `task_group`, `global_control`, `task_arena`, `parallel_for`, concurrency tracker, memory-usage helper, spin barriers, and native thread-parallel helper from the test harness.
- Integration role: exercises the semantics that higher-level parallel algorithms rely on: `run`, `wait`, `run_and_wait`, cancellation propagation, bounded nesting, and interaction with arenas and isolated contexts.
- Risks: several tests are stressy and timing-dependent; memory-leak stabilization loops assume allocator behavior settles; missing-wait tests validate exception-based diagnostics and will be brittle if implementation policy changes; preview-only sections track unstable API surface.
- Study notes: `RunCancellationAndExceptionHandlingTests` is the semantic core; `TestThreadSafety` probes lifecycle/ownership safety under reuse; the stack-overflow tests are specifically about deep stealing and scheduler depth limiting, not Fibonacci correctness.

## `sources/mold/third-party/tbb/test/tbb/test_tbb_fork.cpp`
- Purpose: standalone process-level regression test for scheduler attach/finalize behavior around fork/native-thread nesting and blocking vs non-blocking termination.
- Important symbols/config: `RunWorkersBody`, `RunInNativeThread`, `TestBlockNonblock`, `TestTasksInThread`, `TestNestingTSI`, `TestAutoInit`; uses `tbb::task_scheduler_handle{tbb::attach{}}` and `tbb::finalize(..., std::nothrow)` rather than doctest cases.
- Dependencies: `global_control`, `parallel_for`, `blocked_range`, cache-aligned allocation, harness `NativeParallelFor` and assertions. Platform split is significant: Windows tracks worker thread handles via `concurrent_hash_map`; POSIX uses `fork`, `sigaction`, `sigwait`, `waitpid`, `alarm`.
- Integration role: verifies safe lifecycle of TBB scheduler state when embedding TBB into applications that attach/detach repeatedly, spawn native threads, or fork after scheduler activity.
- Risks: this is highly OS/runtime sensitive; correctness depends on signal handling and child-process timeout logic on POSIX, and on thread-handle termination checks on Windows. It also covers deprecated-ish attach/finalize patterns more than modern high-level usage.
- Study notes: `main()` is the orchestration; `CallParallelFor()` is the warm-up/work trigger that causes worker creation and allocator activity before each lifecycle transition.

## `sources/mold/third-party/tbb/test/tbb/test_tbb_header.cpp`
- Purpose: header/export smoke test ensuring `tbb/tbb.h` exposes the full public API surface and links correctly, including exception classes and debug-mode configuration handling.
- Important symbols/config: macro-based compile/link probes `TestTypeDefinitionPresence*` and `TestFuncDefinitionPresence`; `DefinitionPresence()` enumerates a broad symbol matrix across containers, flow graph, algorithms, synchronization, arenas, info APIs, and preview types. `_DEBUG`, `TBB_USE_DEBUG`, `__TBB_TEST_SECONDARY`, `__TBB_CPF_BUILD`, and `__TBB_NO_IMPLICIT_LINKAGE` are central.
- Dependencies: `common/config.h`, `_config.h`, `tbb/tbb.h`, doctest in the primary build, plus standard exception types.
- Integration role: acts as an umbrella API/ABI presence check for packaging and exported symbol completeness; it is especially relevant to downstream consumers that rely on “include one header, link one library” behavior.
- Risks: it tests presence, not semantics; failures often indicate packaging/config/export issues rather than algorithmic bugs. Debug-macro logic is compiler-specific and intentionally mutates `_DEBUG`, which can expose fragile config assumptions.
- Study notes: `TestExceptionClassesExports()` is the linker/export-sensitive part; `Secondary()` exists solely to support the multi-translation-unit duplicate-definition test paired with the secondary file.

## `sources/mold/third-party/tbb/test/tbb/test_tbb_header_secondary.cpp`
- Purpose: companion TU for `test_tbb_header.cpp` that recompiles it with `__TBB_TEST_SECONDARY=1` to catch multiple-definition/linkage problems.
- Important symbols/config: defines minimal `CHECK`/`CHECK_MESSAGE`, optionally enables `_CRTDBG_MAP_ALLOC` under MSVC debug, then includes `test_tbb_header.cpp` directly.
- Dependencies: intentionally piggybacks on the primary header test rather than duplicating logic.
- Integration role: validates ODR/link hygiene for the umbrella header and associated inline/static definitions when used across multiple translation units.
- Risks: relies on textual inclusion of another `.cpp`, so structure changes in the primary file can easily break this pattern; provides little semantic coverage beyond linkability.
- Study notes: the key detail is that the secondary TU is meant to be linked with the primary object, not run independently.

## `sources/mold/third-party/tbb/test/tbb/test_tick_count.cpp`
- Purpose: small conformance test for `tbb::tick_count` clock properties and cross-thread subtraction behavior.
- Important symbols/config: checks `tick_count::clock_type::is_steady`, verifies equal-value subtraction does not throw under exceptions, and uses a barrier-based multi-threaded test to ensure timestamps from different threads produce positive elapsed times.
- Dependencies: `tbb/tick_count.h`, harness concurrency-limit helper, `SpinBarrier`, and native thread-parallel helper.
- Integration role: guards timing utility behavior that other tests and applications may depend on for duration measurement across threads.
- Risks: cross-thread timing test spins until a non-zero interval is observed; it is simple but timing-based. Coverage is intentionally narrow and does not validate absolute precision.
- Study notes: the most interesting property here is interoperability of timestamps across threads, not just monotonicity.

## `sources/mold/third-party/tbb/test/tbb/test_write_once_node.cpp`
- Purpose: tests `tbb::flow::write_once_node` semantics for single-assignment, repeated reads, receiver propagation, copy construction, concurrent `try_put`, and optional preview APIs.
- Important symbols/config: `simple_read_write_tests`, `parallel_read_write_tests`, `native_body`; preview-gated `test_follows_and_precedes_api`, deduction-guide checks, and `test_try_put_and_wait`. Macros: `N`, `T`, `M`, `__TBB_PREVIEW_FLOW_GRAPH_NODE_SET`, `__TBB_CPP17_DEDUCTION_GUIDES_PRESENT`, `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT`.
- Dependencies: flow graph, harness counting receivers and graph utilities, reserving-node test helper, follows/precedes API test helper, task arenas for constrained execution.
- Integration role: validates flow-graph buffer-node behavior for a single-write cache-like node, including interaction with push, pull, and reserve paths under `try_put_and_wait`.
- Risks: concurrent tests assert specific winner behavior after priming with `-1`; semantics are stable, but preview sections depend on evolving APIs. Graph execution ordering in `try_put_and_wait` cases is carefully constrained with arena serialism and rejecting/limiter nodes.
- Study notes: `clear()` is central to many cases; the `try_put_and_wait` section is the best place to study the node’s interaction with downstream backpressure modes.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_atexit.cpp`
- Purpose: regression test for allocator deadlock/hang when a shared library registers many `atexit` handlers or static destructors before allocator initialization is complete.
- Important symbols/config: exported `dll_isMallocOverloaded` / `exe_isMallocOverloaded` check allocator ownership using `__TBB_malloc_safer_msize`; DLL side creates a static `Foo` whose constructor registers many `atexit` callbacks and optionally tests replaced allocator function safety via `dlsym(RTLD_NEXT, "malloc")`.
- Dependencies: allocator overload harness, platform export macros, optional proxy header on Windows, POSIX `dlfcn`, `malloc_usable_size`, `sigaction` on Unix-like systems.
- Integration role: validates tbbmalloc/tbbmalloc_proxy initialization ordering and compatibility with loader/CRT exit-handler machinery in both executable and shared-library contexts.
- Risks: dual-mode source (`_USRDLL` vs executable) is build-system-sensitive; some paths are skipped for PGO/ASAN/Android; Unix override shims for `free`/`realloc` are invasive and intended only for this targeted regression.
- Study notes: the test is less about allocation correctness than about avoiding recursive-lock/deinit deadlocks during loader teardown.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_compliance.cpp`
- Purpose: broad compliance/stress suite for the scalable allocator C interface, including alignment, zeroing, uniqueness, overflow handling, OOM/`errno`, realloc data preservation, leak stabilization, and multi-threaded behavior under memory limits.
- Important symbols/config: function-pointer indirection (`Rmalloc`, `Rcalloc`, `Rrealloc`, etc.) lets the suite target scalable allocator entry points; `CMemTest` groups scenario tests (`NULLReturn`, `UniquePointer`, `AddrArifm`, `Zerofilling`, `TestAlignedParameters`); `limitMem()` abstracts RLIMIT/job-object memory caps. Numerous OS and sanitizer gates.
- Dependencies: `tbb/scalable_allocator.h`, memory-usage helper, barriers, environment/config helpers, platform APIs for process memory limiting, standard aligned-allocation APIs.
- Integration role: this is the core behavioral contract test for tbbmalloc’s C API, especially compatibility expectations around alignment, `errno`, `realloc(ptr,0)`, and allocation failure paths under pressure.
- Risks: extremely environment-sensitive; memory-limit tests can be flaky across kernels/libcs and are partly skipped on macOS/sanitizers/OpenBSD/UWP. Some checks accept known issues on certain libc implementations. Large allocations and stabilization loops make it heavy.
- Study notes: `CheckArgumentsOverflow`, `InvariantDataRealloc`, and `NULLReturn` are the highest-signal functions for allocator semantics; much of the file is about edge-condition correctness rather than raw performance.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_init_shutdown.cpp`
- Purpose: regressions around allocator initialization/shutdown races, cross-thread deallocation at thread exit, and pthread-key destructor reinitialization behavior.
- Important symbols/config: `Test1` races first-time `scalable_malloc` against synchronized thread completion; `Test2` checks cross-thread free plus thread shutdown ordering using `gPtr`; non-Windows `TestKeyDtor` uses `pthread_key_create` destructor `threadDtor` to free and then reallocate thread-local allocator state.
- Dependencies: scalable allocator API, harness barriers and `NativeParallelFor`, `pthread` on non-Windows.
- Integration role: validates low-level allocator lifecycle safety under thread teardown, which matters for real applications embedding allocator use inside worker threads and TLS destructors.
- Risks: race-oriented by design, with spin waiting and thread orchestration; non-Windows destructor test uses global pointers and assumes allocator reuse patterns for leak detection, so it is implementation-aware.
- Study notes: `threadDtor` is the critical path for understanding allocator reinitialization after TLS teardown.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_lib_unload.cpp`
- Purpose: regression test ensuring dynamic allocator libraries are not unloaded prematurely and that symbol resolution uses the library implementation, not executable-local stubs.
- Important symbols/config: DLL build exports fake `scalable_*` functions that hard-fail if called, plus `anchor()` to force linkage; executable build dynamically loads allocator library, resolves `scalable_malloc/free` and aligned variants, performs allocations, closes the handle, then asserts the library remains resident.
- Dependencies: dynamic library helpers, memory-usage helper, export macros, platform loader APIs (`GetModuleHandle`/`dlsym`).
- Integration role: protects against unload-order and symbol-binding regressions in tbbmalloc proxy/shared-library deployment scenarios.
- Risks: excluded on several configurations where dynamic loading or RUNPATH handling is unreliable; memory stabilization loop assumes repeated load/use/close should stop increasing RSS.
- Study notes: the DLL half is intentionally adversarial; the real check is that the allocator library keeps itself pinned after first use.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_new_handler.cpp`
- Purpose: verifies overloaded global `new` path still honors user-installed `std::new_handler` and throws `std::bad_alloc`.
- Important symbols/config: thread-local `new_handler_called`, `customNewHandler`, recursive `allocateWithException` that increases requested allocation size until failure, and `AllocLoopBody` run in parallel. Guarded by `HARNESS_SKIP_TEST`, `TBB_USE_EXCEPTIONS`, and ASAN exclusion.
- Dependencies: allocator overload harness, standard `new_handler` APIs, harness parallel helper.
- Integration role: checks interoperability between allocator replacement and C++ allocation-failure semantics rather than raw malloc APIs.
- Risks: depends on eventually hitting OOM, so it recursively grows allocations and assumes failure rather than kernel overcommit success; excluded under ASAN because forcing OOM breaks the sanitizer too.
- Study notes: the essential assertion is not just “exception thrown” but “user handler invoked before throw” on every thread.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_overload.cpp`
- Purpose: major validation suite for malloc/new overload/proxy behavior across standard allocation APIs, libc internals, aligned allocators, C++ `new/delete`, OS-specific replacement mechanisms, and an address-range regression.
- Important symbols/config: replicated internal allocator layout constants (`BackRefIdx`, `LargeMemoryBlock`, `LargeObjectHdr`, `minLargeObjectSize`) let the test inspect large-object headers; `scalableMallocCheckSize` verifies allocation size/ownership; platform-specific helpers cover `memalign`, `valloc`, `pvalloc`, `_aligned_malloc`, zone allocators, and replacement logs. Extensive gating via overload-mode macros and platform checks.
- Dependencies: allocator overload harness, `tbbmalloc_proxy` on Windows, environment helpers, `shared_utils.h`, `_utils.h`, loader APIs, libc allocation internals on Unix, Mach malloc zones on macOS.
- Integration role: this is the central end-to-end test that the replacement allocator actually intercepts system/C++ allocation fronts correctly and preserves expected semantics for size, alignment, and ownership.
- Risks: highly platform- and libc-version-sensitive; it intentionally touches non-portable internals like `__libc_malloc`, `mallinfo`, Mach zones, and Windows replacement logging. Internal-structure replication makes it fragile against allocator layout changes.
- Study notes: `CheckStdFuncOverload`, `CheckNewDeleteOverload`, and `FuncReplacementInfoCheck` are the main behavior probes; the final “address range tracker regression” specifically stresses realloc/remap bookkeeping under concurrency.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_overload_disable.cpp`
- Purpose: Windows-only test that environment variable `TBB_MALLOC_DISABLE_REPLACEMENT` disables malloc proxy interception.
- Important symbols/config: uses `__TBB_malloc_safer_msize(ptr,nullptr)==0` as the ownership signal after plain `malloc`; relaunches `test_malloc_overload_disable.exe` with the env var set if not already running in disabled mode.
- Dependencies: allocator overload harness, `tbbmalloc_proxy`, environment helper, internal `src/tbb/environment.h` for boolean env parsing.
- Integration role: validates deployment control for opting out of malloc replacement without relinking.
- Risks: only meaningful on Windows proxy builds; it uses `system()` to relaunch itself, so path/working-directory assumptions matter. The check proves deactivation, not broader allocator correctness.
- Study notes: the three sizes (`16`, `16 KiB`, `2 MiB`) are chosen to sample small/large/huge allocation classes under the disable path.
