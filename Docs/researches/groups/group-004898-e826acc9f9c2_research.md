## `sources/llvm-project/clang/lib/DependencyScanning/DependencyScannerImpl.cpp`
- Purpose: Core orchestration for dependency scanning. It sanitizes scan invocations, reuses scan results across chained `-cc1` jobs, discovers prebuilt module metadata, and optionally kicks off async implicit module builds before the main scan.
- Important symbols/config: `checkHeaderSearchPaths`, `PrebuiltModuleListener`, `visitPrebuiltModule`, `canonicalizeDefines`, `sanitizeDiagOpts`, `createScanCompilerInvocation`, `computePrebuiltModulesASTMap`, `AsyncModuleCompiles`, `AsyncModuleCompile`, `DependencyScanningAction::runInvocation`. Important scan flags include `ModulesStrictContextHash`, `ModulesSerializeOnlyPreprocessor`, `ModulesSkip*`, `ModulesShareFileManager`, `AllowPCHWithDifferentModulesCachePath`, and `ScanningOptimizations::{Macros,VFS}`.
- Dependencies: Uses Clang frontend pieces (`CompilerInstance`, `CompilerInvocation`, `ASTReader`, `GenerateModuleFromModuleMapAction`, `ReadPCHAndPreprocessAction`), dependency-scanning abstractions (`DependencyScanningService`, `DependencyActionController`, `ModuleDepCollector`), and LLVM threading/VFS/crash-recovery utilities.
- Integration role: This is the top-level execution path used by the worker. It prepares a scan-only `CompilerInvocation`, computes stable-directory/prebuilt-module state, attaches a `ModuleDepCollector`, runs preprocessing/PCH loading, and emits discovered module/file dependencies plus rewritten build commands.
- Risks: `checkHeaderSearchPaths` always returns `false`, so mismatch reporting is warning-only here; async module compilation clones compiler instances and relies on module-cache locking plus `CrashRecoveryContext`; `ModulesShareFileManager=true` explicitly trades thread-safety for performance; macro canonicalization intentionally bails out on non-simple macro spellings to avoid semantic changes.
- Study notes: Follow `DependencyScanningAction::runInvocation` first, then `ModuleDepCollector`, then `DependencyScanningWorkerFilesystem`. The stable-dir logic and prebuilt-module visitation are important if scanning correctness differs between cached/prebuilt and implicit modules.

## `sources/llvm-project/clang/lib/DependencyScanning/DependencyScanningFilesystem.cpp`
- Purpose: Implements the dependency-scanning VFS layer with local + shared caches for file status, file contents, real paths, and scanned dependency-directive tokens.
- Important symbols/config: `DependencyScanningWorkerFilesystem::readFile`, `ensureDirectiveTokensArePopulated`, `DependencyScanningFilesystemSharedCache` shard logic, `computeAndStoreResult`, `getOrCreateFileSystemEntry`, `DepScanFile`, `tryGetFilenameForLookup`. Cache keys are absolute GNU-style paths and file `UniqueID`s.
- Dependencies: Wraps an underlying `llvm::vfs::FileSystem` via `ProxyFileSystem`, uses `scanSourceForDependencyDirectives`, `MemoryBuffer`, `hardware_concurrency`, path APIs, and mutexes/atomics for cache coordination.
- Integration role: This filesystem is the scanner’s performance backbone. It deduplicates repeated path/status/content lookups across workers and exposes pre-tokenized dependency directives for directive-only scanning mode.
- Risks: Manual double-checked locking around `DepDirectives` requires the final atomic store ordering to remain last; cache invalidation is intentionally incomplete, especially for “previously missing file now exists” and size-change cases; relative-path normalization depends on a valid absolute CWD snapshot.
- Study notes: The filename-vs-UID split matters: one physical file can be reached by multiple paths, but content caching converges via `UniqueID`. `getOutOfDateEntries` shows what cache staleness the system can currently detect.

## `sources/llvm-project/clang/lib/DependencyScanning/DependencyScanningService.cpp`
- Purpose: Initializes default service options for the dependency scanner.
- Important symbols/config: `DependencyScanningServiceOptions::DependencyScanningServiceOptions()` sets `MakeVFS` to `createPhysicalFileSystem()` and `BuildSessionTimestamp` to `system_clock::now()`.
- Dependencies: LLVM VFS factory and chrono-to-time conversion.
- Integration role: Supplies default filesystem construction and the build-session timestamp used elsewhere for module validation and async module rebuild decisions.
- Risks: Timestamp is captured at service construction, so long-lived services intentionally share one build session; correctness depends on downstream code interpreting that consistently.
- Study notes: Minimal file, but the default `BuildSessionTimestamp` threads through async module validation in `DependencyScannerImpl.cpp`.

## `sources/llvm-project/clang/lib/DependencyScanning/DependencyScanningUtils.cpp`
- Purpose: Small utility implementations for dependency consumer/controller support.
- Important symbols/config: `FullDependencyConsumer::takeTranslationUnitDeps()` moves accumulated TU/module dependency state into a `TranslationUnitDeps`; `CallbackActionController::~CallbackActionController()` is an out-of-line virtual destructor anchor.
- Dependencies: Depends on data structures declared in `DependencyScanningUtils.h`.
- Integration role: Finalizes collected dependency data into the public result object consumed by higher-level clients.
- Risks: `takeTranslationUnitDeps()` drops already-seen modules from `ModuleGraph`, so callers must understand the distinction between direct deps and deduplicated graph entries.
- Study notes: The move-heavy implementation shows this class is intended for one-shot consumption.

## `sources/llvm-project/clang/lib/DependencyScanning/DependencyScanningWorker.cpp`
- Purpose: Per-worker setup and execution wrapper around the scanner action.
- Important symbols/config: `DependencyScanningWorker` constructor registers `ObjectFilePCHContainerReader` and `RawPCHContainerWriter`, optionally wraps the base FS in `TracingFileSystem`, builds `DepFS`, and `computeDependencies()` loops over driver command lines.
- Dependencies: `DependencyScanningAction`, `createCompilerInvocation`, Clang PCH container ops, LLVM VFS overlay/tracing.
- Integration role: Bridges external scan requests into one reusable worker instance. It chooses the effective VFS, forwards non-`-cc1` commands directly to the dependency consumer, and executes the scanner for actual clang jobs.
- Risks: Assumes command line shape (`Cmd[1] == "-cc1"`); effective CWD is applied to the shared scanning FS wrapper, so worker reuse must tolerate per-request directory changes.
- Study notes: This is the easiest entry point for understanding request handling before dropping into `DependencyScanningAction::runInvocation`.

## `sources/llvm-project/clang/lib/DependencyScanning/InProcessModuleCache.cpp`
- Purpose: Provides an in-process `ModuleCache` implementation backed by shared `ModuleCacheEntries`, with memory copies of PCM contents and advisory locking semantics.
- Important symbols/config: `ModuleCacheEntries::flush`, `ReaderWriterLock`, `InProcessModuleCache::{getLock,getModuleTimestamp,updateModuleTimestamp,write,read}`, `makeInProcessModuleCache`. Entry states distinguish unknown/read/written buffers.
- Dependencies: Clang `ModuleCache`/`InMemoryModuleCache`, LLVM advisory locks, filesystem helpers, memory buffers, sandbox bypass APIs.
- Integration role: Used by dependency scanning and async module compilation so module cache coordination stays inside the process and can be shared across worker activity without relying purely on filesystem locks.
- Risks: `flush()` is best-effort and ignores write failures; `ReaderWriterLock` emulates advisory locking with generation counters and condition variables, so misuse could produce subtle wake/unlock races; `read()` caches on-disk content once and then prefers any later in-memory write.
- Study notes: The distinction between `Timestamp` and `ModTime` matters: one is used for build-session freshness, the other tracks PCM payload metadata.

## `sources/llvm-project/clang/lib/DependencyScanning/ModuleDepCollector.cpp`
- Purpose: Collects file/module/prebuilt-module dependencies during preprocessing and AST/module traversal, then synthesizes explicit module build invocations.
- Important symbols/config: `PrebuiltModuleASTAttrs::updateDependentsNotInStableDirs`, `optimizeHeaderSearchOpts`, `optimizeDiagnosticOpts`, `resetBenignCodeGenOptions`, `isPathInStableDir`, `areOptionsInStableDir`, `makeCommonInvocationForModuleBuild`, `ModuleDepCollector::{run,handleTopLevelModule,addAllModuleDeps,applyDiscoveredDependencies,associateWithContextHash}`. Context hashing uses truncated BLAKE3 over compiler version, serialization version, CWD, cc1 args, module deps, and eager-load mode.
- Dependencies: Preprocessor callbacks, `ASTReader`, `ModuleMap`, `DependencyActionController`, `DependencyScanningService`, LLVM hashing and container utilities.
- Integration role: This is the semantic heart of scanning. It observes textual includes and module imports, resolves module graphs, prunes irrelevant options, computes module-specific context hashes, and produces explicit command lines plus dependency payloads for consumers.
- Risks: Several optimizations are intentionally opinionated: pruning header search/VFS state can `report_fatal_error` on inconsistent module metadata; ignoring CWD is conditional and only safe when all visited paths are absolute; prebuilt-module stability is inferred transitively and can disable reuse if any contributing input escapes stable directories.
- Study notes: Read `run()`, then `handleTopLevelModule()`, then the context-hash path. This file explains most of the scanner’s output format and its deduplication behavior.

## `sources/llvm-project/clang/lib/DirectoryWatcher/CMakeLists.txt`
- Purpose: Platform-selective build configuration for `clangDirectoryWatcher`.
- Important symbols/config: Chooses `DirectoryScanner.cpp` plus one backend source based on platform/header availability. Apple uses CoreServices when present; Linux uses `sys/inotify.h` and `Threads`; Windows uses the Win32 backend; other platforms fall back to `default/DirectoryWatcher-not-implemented.cpp`.
- Dependencies: `CheckIncludeFiles`, `find_package(Threads)`, `LLVM_LINK_COMPONENTS support`, `add_clang_library`.
- Integration role: Controls which watcher implementation is compiled and linked into the library, including OS-specific frameworks/system libs.
- Risks: On Linux/macOS, feature detection is header-based, so missing headers silently change behavior to a less capable backend or no backend; thread library linking is always public via `CMAKE_THREAD_LIBS_INIT`.
- Study notes: Useful for understanding why `DirectoryWatcher::create` availability differs by build host and configuration.

## `sources/llvm-project/clang/lib/DirectoryWatcher/DirectoryScanner.cpp`
- Purpose: Shared directory-scanning helpers used by watcher backends for initial synchronization.
- Important symbols/config: `getFileStatus`, `scanDirectory`, `getAsFileEvents`.
- Dependencies: LLVM filesystem/path APIs and `DirectoryWatcher::Event`.
- Integration role: Supplies a portable “initial snapshot” mechanism that backends use before or alongside incremental OS notifications.
- Risks: `scanDirectory` ignores unreadable entries and returns just basenames; `getAsFileEvents` labels every discovered file as `Modified` even though the header comment says `Added`, so semantics are deliberately normalized or the comment is stale.
- Study notes: Compare the comment in `DirectoryScanner.h` with implementation here; that mismatch is worth checking if event semantics matter to callers.

## `sources/llvm-project/clang/lib/DirectoryWatcher/DirectoryScanner.h`
- Purpose: Declares portable helper APIs for directory snapshotting and file-status probing.
- Important symbols/config: `scanDirectory`, `getAsFileEvents`, `getFileStatus`.
- Dependencies: Public `clang/DirectoryWatcher/DirectoryWatcher.h`, LLVM filesystem types, STL containers/`optional`.
- Integration role: Shared header between the platform backends and common helper implementation.
- Risks: The comment for `getAsFileEvents` says `EventKind::Added`, but backends/implementation use `Modified`; consumers should trust code paths over this docstring.
- Study notes: Small file, but the API comments expose intended watcher semantics and one visible doc drift.

## `sources/llvm-project/clang/lib/DirectoryWatcher/default/DirectoryWatcher-not-implemented.cpp`
- Purpose: Fallback backend for unsupported platforms.
- Important symbols/config: `DirectoryWatcher::create` returns `llvm::StringError` saying the feature is not implemented.
- Dependencies: Public `DirectoryWatcher` API and LLVM `Expected`/`StringError`.
- Integration role: Ensures the API fails cleanly at runtime instead of being absent at link time.
- Risks: No compile-time gating for callers; support is discovered only when `create()` is called.
- Study notes: This is the behavior selected by the CMake fallback branch.

## `sources/llvm-project/clang/lib/DirectoryWatcher/linux/DirectoryWatcher-linux.cpp`
- Purpose: Linux `DirectoryWatcher` backend using `inotify` for change events and `epoll` + pipe signaling for coordinated shutdown.
- Important symbols/config: `SemaphorePipe`, `EventQueue`, `DirectoryWatcherLinux`, `InotifyPollingLoop`, `InitialScan`, `EventReceivingLoop`, `DirectoryWatcher::create`. Watches `IN_CREATE`, `IN_DELETE`, `IN_MODIFY`, move events, self-delete/self-move, and optionally `IN_EXCL_UNLINK`.
- Dependencies: POSIX threading and fd APIs, `epoll`, `inotify`, LLVM retry/scope-exit helpers, shared directory-scan helpers.
- Integration role: Provides low-latency file event delivery plus an initial snapshot. One thread polls kernel events into a queue; another serializes delivery to the user callback.
- Risks: Unknown or malformed inotify payloads intentionally hit `llvm_unreachable`; callbacks are serialized through a second thread, but shutdown is reentrant and signaled in multiple places; subdirectories are not treated specially beyond raw inotify events on the watched directory.
- Study notes: The design goal is callback thread-safety, not minimal threading. `WaitForInitialSync` only affects when the initial directory scan runs relative to event delivery.

## `sources/llvm-project/clang/lib/DirectoryWatcher/mac/DirectoryWatcher-mac.cpp`
- Purpose: macOS `DirectoryWatcher` backend built on FSEvents with a serial dispatch queue.
- Important symbols/config: `DirectoryWatcherMac`, `EventStreamContextData`, `eventStreamCallback`, `createFSEventStream`, `stopFSEventStream`, `DirectoryWatcher::create`. Uses `kFSEventStreamCreateFlagFileEvents | kFSEventStreamCreateFlagNoDefer`.
- Dependencies: CoreServices/FSEvents, Grand Central Dispatch, LLVM path/error helpers, shared directory-scan helpers.
- Integration role: Starts FSEvent watching on a serial queue, performs the initial scan on that same queue, and translates coalesced FSEvent notifications into `Modified`, `Removed`, `WatchedDirRemoved`, or invalidation events.
- Risks: The file explicitly documents duplicate/coalesced event behavior from FSEvents; non-file and unsupported event classes often degrade to invalidation; implementation is compiled only for `TARGET_OS_OSX`, otherwise it returns a not-implemented error.
- Study notes: The queue ordering is the key correctness trick: watch begins before initial scan, and event handling is delayed until the scan finishes on the same serial queue.

## `sources/llvm-project/clang/lib/DirectoryWatcher/windows/DirectoryWatcher-windows.cpp`
- Purpose: Windows `DirectoryWatcher` backend using `ReadDirectoryChangesW` with overlapped I/O.
- Important symbols/config: `DirectoryWatcherWindows`, internal `EventQueue`, `InitialScan`, `WatcherThreadProc`, `NotifierThreadProc`, local `error()` helper, `DirectoryWatcher::create`. Uses `FILE_FLAG_OVERLAPPED`, `FILE_LIST_DIRECTORY`, and watches subtree changes.
- Dependencies: Win32 filesystem/event APIs, UTF conversion helpers, LLVM path/error helpers, shared directory-scan helpers.
- Integration role: One thread blocks on directory change notifications, another serializes callback delivery; initial synchronization waits until the watcher is active before scanning.
- Risks: Watches subtrees even though other platforms do not guarantee them; buffer underrun (`BytesTransferred == 0`) forces invalidation because events may be lost; callback delivery happens after UTF-16 to UTF-8 conversion and queueing, so ordering is serialized but not lossless under kernel overflow.
- Study notes: Compare with Linux/macOS: Windows guarantees the watcher is armed before initial scan via `WatcherActive`/`Ready`.

## `sources/llvm-project/clang/lib/Driver/Action.cpp`
- Purpose: Implements the driver’s action graph nodes and offloading metadata propagation.
- Important symbols/config: `Action::getClassName`, `propagateDeviceOffloadInfo`, `propagateHostOffloadInfo`, `propagateOffloadInfo`, `getOffloadingKindPrefix`, `GetOffloadingFileNamePrefix`, `GetOffloadKindName`, plus constructors/anchors for `InputAction`, `BindArchAction`, `OffloadAction`, and all `JobAction` subclasses.
- Dependencies: Driver action/type abstractions, LLVM assertions/unreachable handling.
- Integration role: This is the core data model for compilation phases. The driver builds an action DAG from inputs through preprocessing/compilation/linking/offload bundling, and offload-aware actions propagate host/device context through the graph.
- Risks: Offload propagation assumes consistency and asserts aggressively on mixed host/device state; `DeviceDependences::add(..., unsigned OffloadKindMask)` expands masks into multiple entries, which can change cardinality relative to action lists.
- Study notes: The offload methods matter more than the many trivial constructors. `OffloadAction` encodes how host and device pipelines are tied together.

## `sources/llvm-project/clang/lib/Driver/CMakeLists.txt`
- Purpose: Build configuration for the `clangDriver` library.
- Important symbols/config: `LLVM_LINK_COMPONENTS` includes `BinaryFormat`, `MC`, `Object`, `Option`, `ProfileData`, `Support`, `TargetParser`, `WindowsDriver`; conditional `system_libs` include `version`, `xcselect`, and `LLVM_PTHREAD_LIB`; `add_clang_library(clangDriver ...)` enumerates driver sources and links against `clangDependencyScanning`, `clangFrontend`, `clangSerialization`, `clangLex`, `clangOptions`, and static analysis libs.
- Dependencies: CMake, generated deps `ClangDriverOptions` and `target_parser_gen`.
- Integration role: Defines the driver library composition and shows that dependency scanning is a first-class linked dependency of the driver.
- Risks: Link surface is large and platform-conditional; CMake ordering and generated-header dependencies are important for successful builds.
- Study notes: The source list is a map of driver subsystems; this subset only covers a few of them.

## `sources/llvm-project/clang/lib/Driver/Compilation.cpp`
- Purpose: Implements `Compilation`, the driver runtime object that owns translated args, jobs, temp files, redirects, and job execution/cleanup logic.
- Important symbols/config: ctor/dtor, `getArgsForToolChain`, `CleanupFile*`, `ExecuteCommand`, `ExecuteJobs`, `initCompilationForDiagnostics`, `Redirect`. `getArgsForToolChain` handles `-Xopenmp-target` and `TranslateXarchArgs`/`TranslateArgs`.
- Dependencies: Driver abstractions (`Driver`, `ToolChain`, `Command`, `Job`), LLVM filesystem and output streams, target triple support.
- Integration role: Once the driver has built actions/jobs, `Compilation` manages execution, temp-file lifecycle, and per-toolchain derived argument lists, including offload-specialized argument translation.
- Risks: Cleanup intentionally skips non-writable/non-regular files, so temp-file leaks are possible by design; execution short-circuits only in CL mode, otherwise failures are tracked per action dependency tree; diagnostics mode mutates argument state heavily and forces temp retention.
- Study notes: `ActionFailed` is important for understanding why later jobs are skipped after some failures, especially in offload pipelines.

## `sources/llvm-project/clang/lib/Driver/CreateASTUnitFromArgs.cpp`
- Purpose: Utility entry point for constructing an `ASTUnit` from driver-style command-line arguments.
- Important symbols/config: `CreateASTUnitFromCommandLine` builds a `CompilerInvocation`, applies remapped files and preprocessor toggles, overrides `ResourceDir`/`ModuleFormat`, creates `ASTUnit` state, wraps VFS via `createVFSFromCompilerInvocation`, and calls `LoadFromCompilerInvocation`.
- Dependencies: `CreateInvocationFromArgs`, `CompilerInvocation`, `ASTUnit`, `PCHContainerOperations`, `ModuleCache`, LLVM crash recovery.
- Integration role: Adapts full driver args into the AST/preamble infrastructure used by tooling. It is a bridge from command-line semantics to reusable in-process AST state.
- Risks: If no VFS is provided, it defaults to the physical FS; preamble temp files are still on a real FS even with custom VFS overlays; failed parses can optionally return an `ErrAST` carrying diagnostics instead of a usable AST.
- Study notes: This is tooling-facing glue, not driver execution. The sequencing around captured diagnostics and crash recovery explains why the method is relatively long.

## `sources/llvm-project/clang/lib/Driver/CreateInvocationFromArgs.cpp`
- Purpose: Converts driver-style argv into a `CompilerInvocation`.
- Important symbols/config: `createInvocation` creates diagnostics if needed, injects `-fsyntax-only` before `--`, builds a `driver::Driver`, disables input existence checks, optionally probes precompiled artifacts, builds a `Compilation`, handles `-fdriver-only` and `-###`, then extracts the first clang job’s cc1 args.
- Dependencies: Driver, `Compilation`, `Command`, frontend diagnostic creation, LLVM VFS and host target APIs.
- Integration role: Common helper for tooling and APIs that want driver argument semantics but only need a `CompilerInvocation` for the clang frontend.
- Risks: Multi-job compilations are only accepted when recognized as offload or when `RecoverOnError` is enabled; the “pick first clang job” policy is explicit and can be wrong for callers that need a non-default offload leg.
- Study notes: The forced `-fsyntax-only` insertion is the key behavior change versus invoking the full driver directly.

## `sources/llvm-project/clang/lib/Driver/Distro.cpp`
- Purpose: Detects Linux distribution/codename information from the filesystem.
- Important symbols/config: `DetectOsRelease`, `DetectLsbRelease`, `DetectDistro`, `GetDistro`, and `Distro::Distro` ctor. Supports many Ubuntu codenames, RHEL major versions, Debian major/codename mappings, Fedora/OpenSUSE/Gentoo/Arch/Alpine/Exherbo.
- Dependencies: LLVM VFS for file reads, `MemoryBuffer`, `StringSwitch`, host/process triple APIs.
- Integration role: Supplies distro classification used by driver/toolchain logic when targeting Linux.
- Risks: Detection is heuristic and string-based; real filesystem results are cached in a function-local static, so host distro is effectively process-global; cross-compiling from non-Linux hosts to Linux skips detection on real FS by design.
- Study notes: This code is intentionally conservative. In tests with in-memory VFS, distro detection is re-run and not cached globally.
