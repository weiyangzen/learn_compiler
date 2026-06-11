## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_pools.cpp`
- Purpose: broad behavioral test suite for TBB malloc memory pools, especially `rml::MemoryPool` creation, reset/destroy semantics, fixed-buffer pools, cross-thread ownership, granularity, leak behavior, `pool_identify`, `pool_msize`, and error paths.
- Important symbols/config: callback pairs like `getMallocMem`/`putMallocMem`, `CrossThreadGetMem`/`CrossThreadPutMem`, and `fixedBufGetMem`; global counters `liveRegions`, `putMemAll`, `getMemAll`, `getMemSuccessful`; policy knobs in `rml::MemPoolPolicy` such as `fixedSizePool`, `keepAllMemory`, and `granularity`.
- Dependencies/integration: uses TBB malloc public pool API from `tbb/scalable_allocator.h` plus harness utilities (`SpinBarrier`, `NativeParallelFor`, `LimitTLSKeysTo`). The file validates both public API and callback contract details, so it is tightly coupled to allocator region lifecycle and thread-local storage behavior.
- Risks: many tests depend on allocator internals indirectly via region counts and callback call counts, so timing/cache-policy changes can make them brittle. Some tests intentionally exhaust memory/TLS keys, so failures may be environment-sensitive rather than pure correctness regressions.
- Study notes: good entry points are `TestPoolReset`, `TestSharedPool`, `TestCrossThreadPools`, `TestFixedBufferPool`, `TestPoolKeepTillDestroy`, and `TestPoolCreation`; together they define the expected external semantics of pool callbacks and pool lifetime.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_pure_c.c`
- Purpose: verifies that `tbb/scalable_allocator.h` is consumable from strict C, not C++, while also covering a few allocator API regressions.
- Important symbols/config: compile-time guard `#ifdef __cplusplus`; platform-dependent `ExpectedResultHugePages`; runtime use of `scalable_malloc`, `scalable_free`, `scalable_realloc`, `scalable_calloc`, `scalable_allocation_mode`, and `scalable_allocation_command`.
- Dependencies/integration: depends only on the C-facing scalable allocator API and standard C library. `atexit(MyExit)` specifically checks allocator usability during late process shutdown.
- Risks: the calloc zero-check loop appears suspicious for the `size_t*` case (`*((size_t*)p2+j)` indexes in units of `size_t` while `j` also increments by `sizeof(size_t)`), so the test is conceptually correct but easy to misread and potentially over-steps if maintained carelessly.
- Study notes: useful as the minimum public C ABI contract for the allocator, including command return codes like `TBBMALLOC_OK`, `TBBMALLOC_NO_EFFECT`, and `TBBMALLOC_INVALID_PARAM`.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_regression.cpp`
- Purpose: focused regression tests for historical allocator bugs: thread bootstrap memory leaks, `realloc`/`msize` consistency, and aligned allocation preservation.
- Important symbols/config: `TestBootstrapLeak`, `TestReallocMsize`, `TestAlignedMsize`; uses `utils::GetMemoryUsage()` as an external leak detector and `tbb::detail::is_aligned()` for alignment assertions.
- Dependencies/integration: mixes C++ allocator wrapper `tbb::scalable_allocator<char>` with C-style scalable API (`scalable_malloc`, `scalable_realloc`, `scalable_msize`). This makes it a bridge between the STL-facing layer and the raw malloc ABI.
- Risks: `TestBootstrapLeak` relies on OS/process memory accounting stabilizing and is skipped under ASAN. Leak detection is intentionally heuristic and can be flaky on systems where memory usage reporting is noisy.
- Study notes: this file is a compact map of allocator guarantees that survived regressions: no per-thread bootstrap leakage, preserved payload on grow-realloc, and correct alignment/data retention for aligned realloc.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_shutdown_hang.cpp`
- Purpose: reproducer for shutdown hangs involving background allocator activity during process exit.
- Important symbols/config: `DOCTEST_CONFIG_IMPLEMENT` provides a custom `main`; `GlobalObject` adds randomized destructor delay; `hangOnExitReproducer()` enqueues allocator-heavy work into a `tbb::task_arena`; `processSpawn()` reruns the test in child processes.
- Dependencies/integration: depends on TBB task scheduling (`global_control`, `task_arena`) and scalable allocator API. The parent process runs the child test 100 times to increase reproduction probability for nondeterministic exit races.
- Risks: intentionally probabilistic and platform-conditional. Success mostly means “did not hang”; failure modes may be silent stalls rather than assertion failures.
- Study notes: this is a lifecycle/concurrency stress test, not a functional allocator test. The separate child process is essential because the bug manifests at process teardown.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_used_by_lib.cpp`
- Purpose: tests allocator use across dynamic library load/unload boundaries, both when the library is loaded before worker threads run and when load/unload races with multi-threaded calls.
- Important symbols/config: dual-mode source controlled by `_USRDLL`; exported `callDll()` allocates/frees several scalable allocations; harness-side tests `LoadThreadsUnload()` and `ThreadsLoadUnload()` exercise different loader timings.
- Dependencies/integration: uses `utils::OpenLibrary`, `GetAddress`, and `CloseLibrary`; gated on `__TBB_DYNAMIC_LOAD_ENABLED` and several unsupported/sanitizer configurations. This is about allocator correctness when used by plugin/shared-library consumers.
- Risks: memory “leak” detection is again stabilization-based, so the test reports warnings rather than hard failures in some cases. Loader semantics vary by platform, so configuration guards matter.
- Study notes: the file captures a practical integration contract: TBB malloc must remain safe when code using it lives in a transient shared object.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_malloc_whitebox.cpp`
- Purpose: deep white-box test suite for tbbmalloc internals, compiled by directly including allocator implementation `.cpp` files and exposing private/protected members.
- Important symbols/config: `__TBB_SOURCE_DIRECTLY_INCLUDED`, `__TBB_MALLOC_WHITEBOX_TEST`, `HARNESS_TBBMALLOC_THREAD_SHUTDOWN`, and macro redefinition of `protected`/`private`; exercises `Backend`, `LargeObjectCache`, `BackRefIdx`, `StartupBlock`, TLS bins, huge-page mode, huge-object thresholds, LOC cleanup/collapse, and Windows proxy replacement logging.
- Dependencies/integration: directly includes `frontend.cpp`, `backend.cpp`, `backref.cpp`, `large_objects.cpp`, and `tbbmalloc.cpp`, so it is tightly ABI/source-layout coupled to allocator internals. Harness utilities and environment helpers are used to manipulate cache state and env vars.
- Risks: extremely brittle by design. Refactors of internal names, layout, thresholds, or timing can break tests without changing public behavior. Some tests are architecture-, sanitizer-, OS-, or memory-model-sensitive.
- Study notes: best file for learning allocator internals. High-value anchors are `TestBackRef`, `TestPools`, `TestBackend`, `TestHeapLimit`, `TestLOC`, `TestHugeSizeThreshold`, and `TestReallocDecreasing`; together they expose the allocator’s internal object classification, cache policies, and backend accounting model.

## `sources/mold/third-party/tbb/test/tbbmalloc/test_scalable_allocator.cpp`
- Purpose: validates the STL allocator-facing API: `tbb::scalable_allocator`, `tbb::memory_pool`, `tbb::fixed_pool`, `tbb::memory_pool_allocator`, and optional `std::pmr` integration.
- Important symbols/config: `__TBB_EXTRA_DEBUG`, `TBB_PREVIEW_MEMORY_POOL`, `HARNESS_TBBMALLOC_THREAD_SHUTDOWN`; custom helper allocators `MinimalAllocator` and `NullAllocator`; test helpers from `allocator_test_common.h` and `allocator_stl_test_common.h`.
- Dependencies/integration: exercises allocator requirements (concept/comparison/exceptions/thread safety/STL compatibility) via common harnesses, and also tests nested pools where one pool allocator backs another.
- Risks: heavily depends on generic harness behavior from included test-common headers, so local intent is partly abstracted away. Exception vs non-exception configurations take different paths for fixed pools.
- Study notes: this is the main conformance file for the C++ allocator layer. `TestSmallFixedSizePool` and `TestZeroSpaceMemoryPool` define practical behavior for undersized or unusable pools.

## `sources/mold/third-party/xxhash/.github/dependabot.yml`
- Purpose: minimal Dependabot configuration for GitHub Actions dependency updates.
- Important symbols/config: `version: 2`; single update rule for `package-ecosystem: "github-actions"` in `/` on a weekly schedule.
- Dependencies/integration: only GitHub-hosted workflow action references are covered; there is no package-manager dependency scanning here.
- Risks: action pin drift is only checked weekly, and other ecosystems in the repo are intentionally ignored.
- Study notes: this is pure repo automation metadata, not build logic.

## `sources/mold/third-party/xxhash/.github/workflows/ci.yml`
- Purpose: primary CI matrix for xxHash covering native Linux/macOS/Windows builds, wasm/asm.js, cross-compiled QEMU execution, unofficial CMake build, sanitizers, valgrind, cppcheck, and CLI/runtime tests.
- Important symbols/config: large job matrixes (`xxhash-c-compilers`, `ubuntu-consistency`, `ubuntu-wasm`, `qemu-consistency`, `windows-visualc-general`, `windows-msys2-general`); global concurrency cancellation; many builds force `-Werror`; vector-path tests set `XXH_VECTOR` or `DISPATCH`.
- Dependencies/integration: deeply tied to the root `Makefile`, `cmake_unofficial`, test subdirectories, Emscripten, QEMU user-mode emulators, and GitHub-hosted runner images. It is the executable spec of supported compilers/architectures and feature combinations.
- Risks: comments already document flaky areas, especially AVX512 coverage and cppcheck non-fatal behavior. Matrix breadth is high, so maintenance cost and external runner-image churn are real risks.
- Study notes: read this alongside the `Makefile`; it reveals which targets are treated as release-critical and which macro combinations are expected to compile and run.

## `sources/mold/third-party/xxhash/.github/workflows/scorecard.yml`
- Purpose: scheduled OpenSSF Scorecard supply-chain analysis with SARIF upload.
- Important symbols/config: triggers on branch protection changes, weekly cron, and pushes to `dev`; `permissions: read-all` by default with per-job escalation for `security-events` and `id-token`; pinned action SHAs.
- Dependencies/integration: integrates with GitHub code scanning and artifact upload; `publish_results: true` enables public Scorecard result publication.
- Risks: mostly operational, not code-level. Push trigger is only for `dev`, so other branches do not refresh results directly.
- Study notes: good example of a security-audit workflow using minimal write permissions.

## `sources/mold/third-party/xxhash/Makefile`
- Purpose: central build/test/install script for xxHash library and `xxhsum` CLI, covering static/shared libraries, dispatch builds, cross/run harnesses, package metadata, install layout, and extensive self-tests.
- Important symbols/config: version extraction from `xxhash.h`; automatic `DISPATCH ?= 1` on x86/x64; OS-specific shared library naming and soname handling; key targets `default`, `lib`, `xxhsum`, `check`, `test`, `test-all`, `install`, `uninstall`; compile-time toggles like `XXH_NO_LONG_LONG`, `XXH_NO_XXH3`, `XXH_NO_STREAM`, `XXH_NO_STDLIB`, `XXH_INLINE_ALL`.
- Dependencies/integration: drives sub-builds in `tests/`, `tests/bench`, `tests/collisions`, optional fuzzing, CMake verification, pkg-config generation, and platform-specific installation conventions. The GitHub/Appveyor workflows are thin wrappers around these targets.
- Risks: mixes portability logic, testing, packaging, and policy in one file, so changes can have broad side effects. Some shell fragments assume GNU userland tools and POSIX semantics even though Windows support exists through separate environments.
- Study notes: this file defines the supported feature matrix more clearly than prose docs. The `check`, `test-xxhsum-c`, `noxxh3test`, `nostreamtest`, `namespaceTest`, and install/pkg-config rules are especially useful for understanding external ABI expectations.

## `sources/mold/third-party/xxhash/appveyor.yml`
- Purpose: legacy/secondary Windows CI for Visual Studio and some MinGW/clang scenarios, with several redundant or flaky entries commented out.
- Important symbols/config: environment matrix over `COMPILER`, `ARCH`, `PLATFORM`, `APPVEYOR_BUILD_WORKER_IMAGE`; Visual builds go through `cmake_unofficial`, GCC/MinGW builds use `make`.
- Dependencies/integration: complements GitHub Actions by covering Appveyor-specific Windows images, notably older Visual Studio 2013 in one matrix entry.
- Risks: comments indicate several disabled flaky/redundant cases; maintenance burden is high because it duplicates CI intent already present in GitHub Actions.
- Study notes: most valuable as historical compatibility documentation for older Windows toolchains.

## `sources/mold/third-party/xxhash/cli/xsum_arch.c`
- Purpose: tiny architecture-dispatch implementation unit for the CLI.
- Important symbols/config: dummy global `g_xsumarch_avoid_empty_unit` prevents an empty translation unit; `XSUM_autox86()` maps `XXH_featureTest()` results to human-readable runtime vector strings when `XXHSUM_DISPATCH` is enabled on x86-family builds.
- Dependencies/integration: depends on compile-time x86 detection and `../xxh_x86dispatch.h`. Consumed through `xsum_arch.h`’s `XSUM_ARCH` macro path.
- Risks: only covers x86 dispatch; all other architectures are compile-time classified in the header.
- Study notes: this is purely presentation/diagnostic logic for `xxhsum --version`-style architecture reporting.

## `sources/mold/third-party/xxhash/cli/xsum_arch.h`
- Purpose: compile-time platform/compiler identification header used by the CLI for version/architecture strings.
- Important symbols/config: `XSUM_PROGRAM_VERSION`, `XSUM_CC_VERSION_FMT`, `XSUM_CC_VERSION`, and `XSUM_ARCH`; supports compiler families like Clang/GCC/MSVC/tcc and architectures including x86, ARM/AArch64, PowerPC, MIPS, s390, wasm, and LoongArch.
- Dependencies/integration: includes `xsum_config.h`; optionally declares `XSUM_autox86()` when runtime dispatch is enabled. This feeds user-visible diagnostics rather than hashing behavior directly.
- Risks: detection logic is macro-heavy and easy to bit-rot as new compilers/targets appear. `_M_ARM64EC` is explicitly special-cased, showing how subtle Windows hybrid targets can be.
- Study notes: useful for understanding xxHash’s supported SIMD/runtime-dispatch taxonomy as exposed by the CLI.

## `sources/mold/third-party/xxhash/cli/xsum_bench.c`
- Purpose: benchmarking engine behind `xxhsum` bench modes for multiple xxHash variants, including aligned/unaligned, seeded, secret-based, and streaming forms.
- Important symbols/config: `g_hashesToBench`, `g_testIDs`, `k_testIDs_default`, `g_nbIterations`; timing policy via `TIMELOOP`, `TIMELOOP_MIN`, `XXH_1ST_SPEED_TARGET`; helpers `XSUM_benchHash`, `XSUM_benchMem`, `XSUM_benchFiles`, `XSUM_benchInternal`.
- Dependencies/integration: uses `xsum_output`, `xsum_sanity_check`, `xsum_os_specific`, and `xxhash.h`; optionally includes x86 dispatch. It allocates aligned buffers manually and populates `g_benchSecretBuf` for XXH3 secret-mode benches.
- Risks: uses `clock()` for portability, so benchmark precision is intentionally adaptive but still coarse. Memory sizing logic (`XSUM_findMaxMem`) is heuristic and may behave differently across constrained environments.
- Study notes: the file documents which hash entry points the CLI considers benchmarkable and how it normalizes results. `g_testIDs` is the switchboard for selecting aligned vs unaligned benchmark cases.

## `sources/mold/third-party/xxhash/cli/xsum_bench.h`
- Purpose: public interface for CLI benchmark support.
- Important symbols/config: `NBLOOPS_DEFAULT`, extern globals `g_nbTestFunctions`, `g_testIDs`, `k_testIDs_default`, `g_nbIterations`, plus function declarations for internal-buffer and file-based benchmarks.
- Dependencies/integration: lightweight header used by CLI code to configure and invoke benchmark runs.
- Risks: exposes mutable globals, so caller ordering matters.
- Study notes: the extern globals are effectively the benchmark mode ABI inside the CLI subsystem.

## `sources/mold/third-party/xxhash/cli/xsum_config.h`
- Purpose: low-level portability/configuration header for `xxhsum`.
- Important symbols/config: Windows CRT warning suppression, large-file feature macros, `XSUM_ATTRIBUTE`, POSIX capability detection, Windows Unicode mode selection (`XSUM_WIN32_USE_WCHAR`, `XSUM_WIN32_USE_WMAIN`), `XSUM_API`, `XSUM_NO_TESTS`, and typedefs `XSUM_U8/U32/U64`; convenience size macros `KB/MB/GB`.
- Dependencies/integration: intended as the first include for CLI sources; many later headers depend on its platform, type, and API decoration decisions.
- Risks: feature-test macros like `_POSIX_C_SOURCE`, `_FILE_OFFSET_BITS`, and `_LARGEFILE64_SOURCE` must be defined before some system headers, so include ordering is significant.
- Study notes: this header is the root of xxhsum portability policy. The Windows UTF-16/UTF-8 strategy is decided here, not in the implementation files.

## `sources/mold/third-party/xxhash/cli/xsum_os_specific.c`
- Purpose: platform abstraction layer for console detection, binary mode, UTF-8-safe file/console I/O, file metadata, and Windows argument conversion.
- Important symbols/config: `XSUM_isConsole`, `XSUM_setBinaryMode`, `XSUM_fopen`, `XSUM_vfprintf`, `XSUM_isDirectory`, `XSUM_getFileSize`; on Windows, helpers `XSUM_widenString`, `XSUM_narrowString`, `XSUM_convertArgv`, `XSUM_wmain`; on non-Windows, optional `main()` shim calls `XSUM_main`.
- Dependencies/integration: depends on `xsum_config.h` feature decisions and implements the contract declared in `xsum_os_specific.h`. Emscripten/Node, POSIX, DOS/OS2, Windows, and OpenBSD each have custom branches.
- Risks: cross-platform I/O code is inherently fragile. Windows has multiple execution paths (`wmain` vs `main` + `__wgetmainargs`), and UTF-8 console/file correctness depends on these branches staying aligned.
- Study notes: this file is the key to understanding why `xxhsum` can keep UTF-8 internally while still behaving correctly on Windows terminals and filenames.

## `sources/mold/third-party/xxhash/cli/xsum_os_specific.h`
- Purpose: header for the CLI portability layer.
- Important symbols/config: declares `XSUM_main` as the user-implemented UTF-8 entrypoint plus wrappers for console detection, binary mode, directory/file checks, UTF-8-aware `fopen`, and `vfprintf`.
- Dependencies/integration: includes `xsum_config.h`, `stdio.h`, and `stdarg.h`; the implementation in `xsum_os_specific.c` provides the platform-specific behavior.
- Risks: `XSUM_main` is a required integration point; missing or mismatched definition would break final program linkage.
- Study notes: conceptually, this header isolates “portable CLI core” from “OS-specific bootstrap and I/O”.

## `sources/mold/third-party/xxhash/cli/xsum_output.c`
- Purpose: small logging/output wrapper layer around `XSUM_vfprintf`.
- Important symbols/config: global `XSUM_logLevel = 2`; functions `XSUM_log`, `XSUM_output`, `XSUM_logVerbose`.
- Dependencies/integration: depends on `xsum_os_specific.h` for UTF-8-capable `XSUM_vfprintf`. This centralizes stderr/stdout writes so Windows console handling stays consistent.
- Risks: global log level is process-wide mutable state.
- Study notes: all higher-level CLI messaging should flow through here to preserve encoding behavior.

## `sources/mold/third-party/xxhash/cli/xsum_output.h`
- Purpose: declarations for the CLI output/logging subsystem.
- Important symbols/config: exposes `XSUM_logLevel` and the three printf-like wrappers with GCC-style format annotations.
- Dependencies/integration: includes `xsum_config.h`; used throughout the CLI to avoid direct `printf`/`fprintf`.
- Risks: none beyond shared global verbosity state.
- Study notes: the format annotations are relevant for compile-time diagnostics under GCC/Clang-style compilers.
