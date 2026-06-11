## `sources/mold/third-party/tbb/src/tbb/tools_api/ittnotify_static.c`
Implements the static side of Intel ITT notify: it defines the global state object, lazy-init stubs, dynamic collector loading, legacy compatibility shims, and local fallback objects for domains/strings/counters/histograms when the collector is not yet attached or absent.

- Important symbols/configuration: `ittnotify_lib_name` chooses the shared library name by OS; `LIB_VAR_NAME` selects the env var (`INTEL_LIBITTNOTIFY32/64`) used to override the collector path; `_N_(_ittapi_global)` is the central mutable state; `api_list[]` maps exported ITT entrypoints to function-pointer slots and fallback/null implementations; `__itt_init_ittlib_name` / `__itt_fini_ittlib_name` are indirection hooks for init/fini.
- Dependencies: relies heavily on `ittnotify_config.h`, `ittnotify.h`, `legacy/ittnotify.h`, and macro-expanded API inventories from `ittnotify_static.h`; also depends on platform loader/thread helpers such as `__itt_load_lib`, `__itt_get_proc`, `__itt_mutex_*`, `__itt_thread_id`, `PTHREAD_SYMBOLS`, `DL_SYMBOLS`.
- Integration role: bridges compile-time ITT API calls to an optional runtime collector. If the collector is present, `init_ittlib` loads it and patches function pointers; if not, many APIs degrade to no-ops while object-creation helpers can still cache handles locally. It also exposes resource-release hooks used by static builds and malloc-side teardown.
- Risks: extensive macro metaprogramming makes control flow hard to audit; multiple functions lock `_ittapi_global` and then call helpers that also lock, so correctness depends on exact macro/lock behavior; `__itt_get_env_var` uses one static buffer for multiple calls; Android path detection and env mutation are platform-fragile; pointer casts between data/function pointers are non-portable but intentionally suppressed on MSVC.
- Study notes: focus first on `ITT_STUB/ITT_STUBV`, `api_list[]`, `_ittapi_global`, `__itt_get_lib_name`, `__itt_get_groups`, `init_ittlib`, and `fini_ittlib`; they explain almost the entire dispatch model.

## `sources/mold/third-party/tbb/src/tbb/tools_api/ittnotify_static.h`
Macro inventory of ITT APIs. The same file is included multiple times with different `ITT_STUB`/`ITT_STUBV` definitions to generate fallback wrappers, function-pointer declarations, and API metadata tables.

- Important symbols/configuration: `__ITT_INTERNAL_INIT` gates the small subset with static local implementations (for example `domain_create`, `string_handle_create`, `counter_create`, pause/resume, thread naming, histogram helpers); the non-internal branch lists the broader API surface, grouped by `__itt_group_*`.
- Dependencies: requires `ittnotify_config.h` plus caller-provided `ITT_STUB`/`ITT_STUBV` macros. The file is data-driven input to `ittnotify_static.c`, not a standalone header with normal declarations.
- Integration role: centralizes the ABI inventory so the library can build function pointer storage, init stubs, null fallbacks, and DLL symbol lookup tables from one source of truth.
- Risks: correctness depends on inclusion context. A missing or mismatched macro definition changes generated code silently; symbol names in `func_name_in_dll` must stay aligned with actual collector exports.
- Study notes: treat it as an X-macro table. Read it alongside the two inclusion sites in `ittnotify_static.c` to see how the same rows become wrappers vs metadata.

## `sources/mold/third-party/tbb/src/tbb/tools_api/ittnotify_types.h`
Defines ITT feature-group bitmasks and the helper macro that materializes the string-to-group lookup table.

- Important symbols/configuration: `__itt_group_id` enum assigns bit positions for `legacy`, `control`, `thread`, `mark`, `sync`, `counter`, `frame`, `heap`, `structure`, `module`, etc.; `ITT_GROUP_LIST(varname)` expands to a static array mapping names like `"control"` to IDs.
- Dependencies: standalone except for pack pragmas; consumed by the static loader when parsing `INTEL_ITTNOTIFY_GROUPS`.
- Integration role: provides the feature-selection vocabulary used both by environment configuration and by per-symbol group tagging in `ittnotify_static.h`.
- Risks: `__itt_group_all = -1` assumes signed bitmask semantics; splitter sentinels (`__itt_group_splitter_min/max`) are used as range markers elsewhere, so reordering values would be dangerous.
- Study notes: map these IDs directly to the `group` column in the stub table and to `__itt_get_groups()` in `ittnotify_static.c`.

## `sources/mold/third-party/tbb/src/tbb/tools_api/legacy/ittnotify.h`
Legacy public ITT API header. It provides platform/calling-convention setup, versioned function-pointer naming macros, and macro-based user-facing APIs for control, thread naming, sync events, events, memory access, state, and frame instrumentation.

- Important symbols/configuration: platform detection (`ITT_OS*`, `ITT_PLATFORM*`), calling conventions (`ITTAPI`, `LIBITTAPI`), versioning macros (`ITT_VERSIONIZE`, `ITTNOTIFY_NAME`), and convenience call wrappers like `ITTNOTIFY_VOID` / `ITTNOTIFY_DATA`; `INTEL_NO_MACRO_BODY` and `INTEL_NO_ITTNOTIFY_API` can suppress macro bodies.
- Dependencies: uses `ITT_STUB/ITT_STUBV` to declare extern function pointers; interlocks with the static loader implementation that fills those pointers.
- Integration role: this is the compatibility surface older code compiles against. Call sites typically expand to indirect calls through versioned pointer variables populated by `ittnotify_static.c` or a dynamic collector.
- Risks: macro-heavy API can obscure whether a call is direct, indirect, or compiled out; behavior differs by UNICODE/Windows mode; versioned symbol-name construction must exactly match loader expectations.
- Study notes: the top half is infrastructure, the lower blocks are API families. The actual runtime behavior only becomes clear when paired with `ittnotify_static.c`.

## `sources/mold/third-party/tbb/src/tbb/version.cpp`
Minimal runtime version export for TBB.

- Important symbols/configuration: `TBB_runtime_interface_version()` returns `TBB_INTERFACE_VERSION`; `TBB_runtime_version()` returns a static `TBB_VERSION_STRING`.
- Dependencies: `oneapi/tbb/version.h` supplies the version macros.
- Integration role: exposes a stable C ABI for consumers/tools to query linked runtime version information without depending on C++ name mangling.
- Risks: essentially none in this file; ABI correctness depends on macro definitions staying consistent with the built library.
- Study notes: useful as an anchor when tracing how TBB publishes runtime identity to external binaries.

## `sources/mold/third-party/tbb/src/tbb/waiters.h`
Defines several waiter strategies used by the scheduler when threads have no immediate work: spinning/backoff only, sleeping on a monitor, and coroutine-aware suspension.

- Important symbols/configuration: `waiter_base` owns `arena& my_arena` and `stealing_loop_backoff my_backoff`; `outermost_worker_waiter` decides whether workers should leave or keep polling; `external_waiter` respects a `d1::wait_context`; `coroutine_waiter` exists under `__TBB_RESUMABLE_TASKS`.
- Dependencies: `oneapi/tbb/detail/_task.h`, `scheduler_common.h`, `arena.h`, `threading_control.h`; uses arena APIs like `is_empty`, `is_recall_requested`, `advertise_new_work`, `out_of_work`, and the waiting-threads monitor.
- Integration role: encapsulates “what a parked thread should do next” for different scheduler contexts. The worker path is especially tied to arena recall/retention policy and priority handling.
- Risks: behavior is timing-sensitive; delayed-leave logic mixes wall-clock polling with scheduler state and client activity, so regressions here can affect responsiveness or oversubscription; correctness also depends on `slot.task_pool` relaxed loads being sufficient.
- Study notes: start with `outermost_worker_waiter::continue_execution` and `pause`; they capture the main leave-vs-stay policy. `external_waiter` and `coroutine_waiter` layer alternative wakeup predicates on top of the same backoff/sleep base.

## `sources/mold/third-party/tbb/src/tbbbind/CMakeLists.txt`
Build script for `tbbbind`, the optional affinity/topology helper library backed by hwloc.

- Important symbols/configuration: `tbbbind_build(TBBBIND_NAME REQUIRED_HWLOC_TARGET)` is the core function; exports `TBB::${TBBBIND_NAME}` alias; defines `__TBBBIND_BUILD`; sets SONAME/version from `TBBBIND_BINARY_VERSION`; conditionally applies a platform `.def` export file via `TBB_DEF_FILE_PREFIX`.
- Dependencies: requires an hwloc CMake target (`PkgConfig::HWLOC`, `HWLOC::hwloc_1_11`, `HWLOC::hwloc_2`, `HWLOC::hwloc_2_5`); also consumes project-wide flags/macros such as `TBB_CXX_STD_FLAG`, `tbb_handle_ipo`, `tbb_install_target`.
- Integration role: can produce multiple ABI variants (`tbbbind`, `tbbbind_2_0`, `tbbbind_2_5`) depending on available hwloc versions, letting core TBB use separate topology backends.
- Risks: export-file handling is linker/platform-sensitive; the comment about avoiding `target_link_libraries` for `/DEF` shows a known Windows quirk; target creation silently skips when required hwloc targets are absent.
- Study notes: the bottom branch explains packaging strategy: either one pkg-config-provided target or several named hwloc-versioned builds.

## `sources/mold/third-party/tbb/src/tbbbind/def/lin32-tbbbind.def`
Linux 32-bit version script fragment controlling exported `tbbbind` symbols.

- Important symbols/configuration: exports only `__TBB_internal_initialize_system_topology`, `__TBB_internal_apply_affinity`, `__TBB_internal_restore_affinity`, `__TBB_internal_allocate_binding_handler`, `__TBB_internal_deallocate_binding_handler`, `__TBB_internal_get_default_concurrency`, and `__TBB_internal_destroy_system_topology`.
- Dependencies: consumed by linker flags configured from `CMakeLists.txt`.
- Integration role: narrows the shared-library ABI to the internal TBB-facing entrypoints implemented in `tbb_bind.cpp`.
- Risks: missing exports would break runtime dynamic binding; extra exports would widen ABI unintentionally.
- Study notes: compare directly with `tbb_bind.cpp` extern `"C"` exports.

## `sources/mold/third-party/tbb/src/tbbbind/def/lin64-tbbbind.def`
Linux 64-bit version script fragment; functionally the same export surface as the 32-bit file.

- Important symbols/configuration: same seven `__TBB_internal_*` exports.
- Dependencies: linker consumes it for symbol visibility control.
- Integration role: keeps the 64-bit `tbbbind` ABI minimal and aligned with the implementation.
- Risks: any divergence from the implementation or other platform export files would create platform-specific ABI mismatches.
- Study notes: identical content suggests architecture-specific files exist mainly to fit the build-system naming convention.

## `sources/mold/third-party/tbb/src/tbbbind/def/mac64-tbbbind.def`
macOS export list for `tbbbind`.

- Important symbols/configuration: exports only `___TBB_internal_initialize_system_topology`, `___TBB_internal_get_default_concurrency`, and `___TBB_internal_destroy_system_topology`; macOS symbol names are prefixed with an extra underscore.
- Dependencies: used by the linker when `TBB_DEF_FILE_PREFIX` selects the macOS file.
- Integration role: much smaller export set than Linux/Windows, implying affinity-apply/restore and handler allocation are not exposed from this build variant.
- Risks: the reduced symbol set is notable; if shared code expects the fuller Linux/Windows surface, macOS must be using a different integration path.
- Study notes: this asymmetry is worth checking against higher-level TBB loading code; it is the most ABI-significant difference among the `.def` files shown.

## `sources/mold/third-party/tbb/src/tbbbind/def/win32-tbbbind.def`
Windows 32-bit module-definition file for `tbbbind`.

- Important symbols/configuration: exports the same seven `__TBB_internal_*` functions as the Linux files under an `EXPORTS` block.
- Dependencies: injected into linker flags by CMake.
- Integration role: defines the DLL ABI surface explicitly, bypassing compiler export decoration.
- Risks: Windows export naming is sensitive to calling convention and mangling; using a `.def` file avoids some of that, but the names must match the `extern "C"` exports exactly.
- Study notes: aligns cleanly with `tbb_bind.cpp`; compare with the CMake comment about `/DEF` handling.

## `sources/mold/third-party/tbb/src/tbbbind/def/win64-tbbbind.def`
Windows 64-bit module-definition file for `tbbbind`; same export list as win32.

- Important symbols/configuration: identical seven exports.
- Dependencies: linker-side ABI control.
- Integration role: keeps the DLL interface stable across Windows architectures.
- Risks: same as win32; divergence across 32/64-bit export files would be costly for dynamic loading.
- Study notes: together with the Linux files, this confirms the intended full exported surface outside macOS.

## `sources/mold/third-party/tbb/src/tbbbind/tbb_bind.cpp`
Implements `tbbbind`: a hwloc-backed topology singleton plus per-arena/thread `binding_handler` objects that save, constrain, apply, and restore thread CPU affinity.

- Important symbols/configuration: `system_topology` owns parsed hwloc topology state, process affinity masks, NUMA/core-type index tables, and optional Windows processor-group masks; feature gates include `HWLOC_API_VERSION`, `__TBBBIND_HWLOC_HYBRID_CPUS_INTERFACES_PRESENT`, `__TBBBIND_HWLOC_WINDOWS_API_AVAILABLE`; exported C ABI functions are the `__TBB_internal_*` entrypoints at the bottom.
- Dependencies: hwloc API is fundamental; also uses TBB assertions/config headers. Windows-specific processor-group support depends on hwloc 2.5+ headers and `hwloc/windows.h`.
- Integration role: provides runtime topology discovery and affinity enforcement for TBB schedulers. `binding_handler` snapshots each slot’s current affinity, computes a constrained mask from NUMA/core-type/max-threads-per-core inputs, applies it on entry, and restores the prior mask on exit.
- Risks: singleton lifetime is manual (`construct`/`destroy`) and not synchronized here; parsing failure degrades to stub topology data, so callers may get valid-looking but low-fidelity results; Windows processor-group logic is subtle and version-gated; many assertions enforce invariants only in assert-enabled builds.
- Study notes: understand this file in layers: `topology_initialization`, `numa_topology_parsing`, `core_types_topology_parsing`, then `binding_handler::apply_affinity`. The exported C wrappers are thin adapters over those internals.

## `sources/mold/third-party/tbb/src/tbbmalloc/CMakeLists.txt`
Build script for `tbbmalloc`, the allocator library.

- Important symbols/configuration: builds from allocator sources plus `../tbb/itt_notify.cpp`; defines `__TBBMALLOC_BUILD`; disables direct dynamic ITT loading in static builds via `__TBB_DYNAMIC_LOAD_ENABLED=0` and `__TBB_SOURCE_DIRECTLY_INCLUDED=1`; conditionally defines `__TBB_USE_ITT_NOTIFY` on supported platforms/configurations.
- Dependencies: links `Threads::Threads` plus common TBB link flags/libs; uses C linker language despite C++ sources, which is an ABI/build choice; optional Apple framework packaging is supported.
- Integration role: wires allocator implementation, profiling hooks, symbol export control (`tbbmalloc.def` via prefix), and installation metadata into the overall TBB build.
- Risks: profiling support is excluded on several architectures/modes, so behavior differs materially by target; clearing `CMAKE_CXX_IMPLICIT_LINK_LIBRARIES` is unusual and makes explicit link configuration more important.
- Study notes: the conditional `__TBB_USE_ITT_NOTIFY` logic explains why malloc-side headers have so many no-op profiling macros.

## `sources/mold/third-party/tbb/src/tbbmalloc/Customize.h`
Customization layer for `tbbmalloc`: connects allocator code to TBB assertions, low-level utilities, optional ITT instrumentation, malloc proxy hooks, and aggregator abstractions.

- Important symbols/configuration: `MALLOC_ASSERT`/`MALLOC_ASSERT_EX` map to `__TBB_ASSERT*`; `MALLOC_DEBUG` defaults to `TBB_USE_DEBUG`; `MALLOC_ITT_*` macros either call ITT sync notifications or compile to no-ops; `MALLOC_EXTRA_INITIALIZATION` invokes `rml::internal::init_tbbmalloc()`.
- Dependencies: `oneapi/tbb/detail/_utils.h`, `_assert.h`, `Synchronize.h`, `../tbb/itt_notify.h` when enabled, and `../tbbmalloc_proxy/proxy.h`; also uses TBB aggregator types.
- Integration role: central header that normalizes allocator-side infrastructure so core malloc code can stay mostly platform-agnostic and optionally instrumented.
- Risks: behavior changes substantially with `__TBB_USE_ITT_NOTIFY`, `TBB_USE_PROFILING_TOOLS`, and proxy-overload macros; weak-symbol proxy detection on Unix-like systems is linker/toolchain-sensitive.
- Study notes: if tracing allocator instrumentation or startup, this is the first header to inspect.

## `sources/mold/third-party/tbb/src/tbbmalloc/MapMemory.h`
OS-specific virtual-memory allocation helpers for `tbbmalloc`.

- Important symbols/configuration: `MapMemory` and `UnmapMemory` are the public helpers here; Unix-like builds use `mmap`, Windows uses `VirtualAlloc/VirtualFree`, fallback platforms use `malloc/free`; huge-page handling distinguishes `REGULAR`, `PREALLOCATED_HUGE_PAGE`, and `TRANSPARENT_HUGE_PAGE`; `MEMORY_MAPPING_USES_MALLOC` records whether recursion hazards exist.
- Dependencies: platform VM APIs plus allocator utilities like `isAligned`, `HUGE_PAGE_SIZE`, `PageType`, and `MALLOC_ASSERT`.
- Integration role: abstracts raw region acquisition/release for backend allocators, including transparent-huge-page alignment logic in `mmapTHP`.
- Risks: `mmapTHP` assumes address growth/downward-hint behavior and manually trims oversized mappings; failure paths try to preserve `errno`, which is easy to regress; fallback-to-`malloc` builds cannot support recursion protection.
- Study notes: study `mmapTHP` carefully; it is the most allocator-specific, nontrivial path in the file.

## `sources/mold/third-party/tbb/src/tbbmalloc/Statistics.h`
Optional compile-time statistics collection for allocator events.

- Important symbols/configuration: `counter_type` and `common_counter_type` enumerate tracked events; under `COLLECT_STATISTICS`, `statistic[MAX_THREADS][NUM_OF_BINS+1]` stores counts, `STAT_increment` updates them, `initStatisticsCollection` enables logging from env, and `STAT_print` writes per-thread log files.
- Dependencies: expects macros like `COLLECT_STATISTICS`, `MALLOCENV_COLLECT_STATISTICS`, `USE_PTHREAD`, and stdio/process APIs.
- Integration role: debug/analysis support for understanding allocator behavior by bin and thread, not part of the allocator fast path when disabled.
- Risks: fixed-size global arrays cap reporting at `MAX_THREADS`; no synchronization is shown around counter updates; file output names are process/thread-derived and can collide across runs.
- Study notes: because all logic is macro-gated, verify whether `COLLECT_STATISTICS` is enabled anywhere before treating this as active code.

## `sources/mold/third-party/tbb/src/tbbmalloc/Synchronize.h`
Small synchronization primitives for `tbbmalloc`.

- Important symbols/configuration: `MallocMutex` is a zero-initializable spin mutex built on `std::atomic_flag`; `scoped_lock` is the required RAII guard; `SpinWaitWhileEq`, optional `SpinWaitUntilEq`, and `AtomicBackoff` wrap TBB utility spin/backoff helpers.
- Dependencies: `oneapi/tbb/detail/_utils.h`, `<atomic>`, and `__TBB_SOURCE_DIRECTLY_INCLUDED`/`USE_PTHREAD` for one conditional helper.
- Integration role: provides allocator-safe locking primitives without constructors or heavier runtime dependencies, suitable for low-level/global allocator state.
- Risks: pure spinning can be expensive under contention; `try_lock` and `lock` use default memory orders except explicit release on unlock, so reasoning depends on atomic_flag defaults; zero-init requirement is a real invariant.
- Study notes: this is intentionally minimal. Its design constraints are allocator bootstrap safety and low-level embeddability, not fairness.

## `sources/mold/third-party/tbb/src/tbbmalloc/TypeDefinitions.h`
Architecture and threading-model detection header for `tbbmalloc`.

- Important symbols/configuration: sets `__ARCH_x86_64`, `__ARCH_ipf`, `__ARCH_x86_32`, or `__ARCH_other`; selects `USE_WINTHREAD` on Windows and `USE_PTHREAD` otherwise; forces `__STDC_LIMIT_MACROS`; then includes `Customize.h` and `shared_utils.h`.
- Dependencies: preprocessor-only until it includes customization/shared utility headers.
- Integration role: normalizes platform feature macros early so the allocator codebase can branch on a stable local vocabulary.
- Risks: architecture detection is intentionally coarse; non-x86 Unix-like targets collapse into `__ARCH_other`, so any hidden assumptions elsewhere matter; comments imply this is the canonical place for allocator-side customization injection.
- Study notes: read this before deeper allocator files to understand which platform macros the rest of `tbbmalloc` is expected to use.
