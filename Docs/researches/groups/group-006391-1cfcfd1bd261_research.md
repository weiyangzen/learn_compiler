## `sources/llvm-project/llvm/lib/Support/Unix/COM.inc`
- Purpose: Unix stub for LLVM COM initialization RAII; unlike Windows COM, Unix has no setup/teardown work here.
- Important symbols: `llvm::sys::InitializeCOMRAII::{InitializeCOMRAII, ~InitializeCOMRAII}`; constructor ignores `COMThreadingMode` and `SpeedOverMemory`.
- Dependencies/integration: relies on the cross-platform COM-facing API existing elsewhere; this file supplies the Unix specialization.
- Risks: easy to assume COM-related flags matter on Unix, but they are intentionally ignored.
- Study note: this is a portability no-op, useful mainly to keep higher-level code platform-agnostic.

## `sources/llvm-project/llvm/lib/Support/Unix/DynamicLibrary.inc`
- Purpose: Unix implementation hooks for `DynamicLibrary` using `dlopen`/`dlsym`/`dlclose`, plus fallback symbol lookup for a few well-known globals.
- Important symbols/config: `DynamicLibrary::HandleSet::{~HandleSet,DLOpen,DLClose,DLSym}`, `DoSearch`, `HAVE_DLOPEN`, platform branches for `__CYGWIN__`, `__APPLE__`, `__GLIBC__`.
- Dependencies: libc `dlfcn.h`; LLVM uses `llvm::reverse`, `DynamicLibrary::Invalid`, `DynamicLibrary::SearchOrder`.
- Integration role: backs LLVM’s runtime DSO loading and process/global symbol resolution; destructor also resets `SearchOrder` to linker default after shutdown.
- Risks: loads with `RTLD_LAZY | RTLD_GLOBAL`, so symbol visibility is broad; missing `dlopen` support degrades to inert behavior; explicit symbol table in `DoSearch` is intentionally tiny and platform-specific.
- Study note: `DoSearch` exists because some symbols are awkward to find through normal dynamic lookup, especially on Darwin/glibc edge cases.

## `sources/llvm-project/llvm/lib/Support/Unix/Jobserver.inc`
- Purpose: Unix-side `JobserverClientImpl` for GNU make-style jobserver coordination via POSIX pipe or FIFO.
- Important symbols/config: `JobserverClientImpl::{JobserverClientImpl,~JobserverClientImpl,tryAcquire,release}`, `JobserverConfig::{PosixPipe,PosixFifo}`, `HasImplicitSlot`, `NumJobs`, `ReadFD`, `WriteFD`.
- Dependencies: POSIX `dup/open/fcntl/read/write/close`; LLVM `SmallVector`, `JobSlot`, `LLVM_DEBUG`, atomics.
- Integration role: lets LLVM tools participate in an inherited build-system token pool instead of oversubscribing parallel work.
- Risks: constructor silently abandons initialization on many setup failures; FIFO mode opens write end lazily, so failed `release()` can effectively lose a token; `NumJobs` is inferred by draining all tokens and asserts `>= 1`.
- Study note: the first acquire always returns the make-provided implicit slot; explicit slots are single-byte tokens round-tripped through the jobserver FD.

## `sources/llvm-project/llvm/lib/Support/Unix/Memory.inc`
- Purpose: generic Unix mapped-memory utilities for allocation, protection changes, release, and instruction-cache invalidation.
- Important symbols/config: `getPosixProtectionFlags`, `Memory::{allocateMappedMemory,releaseMappedMemory,protectMappedMemory,InvalidateInstructionCache}`, `MF_*` flags, `MAP_ANON`, `PROT_MPROTECT`, architecture branches.
- Dependencies: `mmap/munmap/mprotect`, page-size queries via `Process::getPageSizeEstimate()`, alignment helpers, `ValgrindDiscardTranslations`.
- Integration role: core support for JIT/executable-memory users and other LLVM subsystems needing page-granular protection control.
- Risks: huge-page hint is explicitly unimplemented; executable pages may trigger extra `mprotect`/cache-flush behavior; near-allocation hint falls back recursively to unconstrained allocation; architecture-specific icache logic is delicate.
- Study note: ARM/PowerPC branches show why `PROT_EXEC` without `PROT_READ` is not always workable when flushing instruction caches.

## `sources/llvm-project/llvm/lib/Support/Unix/Path.inc`
- Purpose: large Unix implementation of LLVM filesystem/path APIs: executable discovery, cwd, file creation/removal, stat/status, mapping, directory iteration, path expansion, temp/config/cache dirs, and some platform-optimized copy behavior.
- Important symbols/config: `getMainExecutable`, `current_path`, `create_*`, `remove`, `is_local`, `openFile`, `mapped_file_region`, `directory_iterator_*`, `real_path`, `readlink`, `path::{home_directory,user_config_directory,cache_directory,system_temp_directory}`; many OS feature macros (`STATVFS`, `F_GETPATH`, `TRY_PROC_SELF_FD`, Apple/AIX/MVS branches).
- Dependencies: heavy POSIX surface (`stat`, `statvfs/statfs`, `open`, `fcntl`, `mmap`, `readdir`, `readlink`, `chmod`, `futimens`, `madvise`, etc.), plus LLVM sandbox hooks and path/Twine/file-status abstractions.
- Integration role: this is the main Unix backend for `llvm::sys::fs` and `llvm::sys::path`, so many higher-level tools transitively depend on it.
- Risks: behavior varies materially by platform; many APIs treat special files conservatively; `remove_directories_impl` is recursive; open/realpath logic depends on procfs or OS-specific facilities; MVS text/binary tagging is subtle and easy to regress.
- Study note: the file is a portability map more than a single algorithmic unit; study by feature cluster rather than top-to-bottom.

## `sources/llvm-project/llvm/lib/Support/Unix/Process.inc`
- Purpose: generic Unix backend for `Process` utilities: PID/page size/malloc usage/time usage, core-dump suppression, stdio FD repair, terminal capability queries, RNG, and no-cleanup exit.
- Important symbols/config: `Process::{getProcessId,getPageSize,GetMallocUsage,GetTimeUsage,PreventCoreFiles,FixupStandardFileDescriptors,SafelyCloseFileDescriptor,Standard*IsDisplayed,Standard*HasColors,GetRandomNumber,ExitNoCleanup}`, `FDCloser`, `LLVM_ENABLE_THREADS`.
- Dependencies: `getrusage`, `mallinfo/mallctl/sbrk`, `rlimit`, `sigprocmask`/`pthread_sigmask`, `isatty`, `ioctl(TIOCGWINSZ)`, `/dev/urandom`.
- Integration role: shared low-level process/runtime support consumed by diagnostics, file handling, JIT memory sizing, and CLI output formatting.
- Risks: `SafelyCloseFileDescriptor` blocks all signals around `close`, which is careful but invasive; terminal width helpers use env/ioctl heuristics; `PreventCoreFiles` has Linux-specific semantics and macOS crash-reporter manipulation.
- Study note: this file mixes pure helpers with process-global side effects; the latter are the parts most likely to matter in debugging.

## `sources/llvm-project/llvm/lib/Support/Unix/Program.inc`
- Purpose: Unix process-spawning and waiting implementation, plus executable lookup, stdio mode conversion, encoded file writing, and command-line size checks.
- Important symbols/config: `findProgramByName`, `Execute`, `Wait`, `RedirectIO`, `RedirectIO_PS`, `SetMemoryLimits`, `commandLineFitsWithinSystemLimits`, `HAVE_POSIX_SPAWN`, `USE_NSGETENVIRON`.
- Dependencies: `fork/execve/execv`, `posix_spawn`, `wait4/waitid`, `alarm/sigaction`, `setrlimit`, environment handling, LLVM `ProcessInfo`, `ProcessStatistics`, `StringSaver`.
- Integration role: the core Unix engine behind `llvm::sys::Program` for launching subprocesses with optional env/redirects/timeouts.
- Risks: timeout handling uses `SIGALRM`, with a comment noting delivery may hit another thread; fork path mutates stdio and memory limits in child only; detached mode disables `posix_spawn`; `Wait` mixes polling/timeouts/signals and has race caveats in comments.
- Study note: fast path is `posix_spawn` when possible; fallback to `fork/exec` is used when limits or detaching require child-side setup.

## `sources/llvm-project/llvm/lib/Support/Unix/Signals.inc`
- Purpose: Unix signal-handling support for cleanup-on-signal, interrupt/info callbacks, one-shot SIGPIPE handling, and crash stack traces.
- Important symbols/config: `RegisterHandlers`, `SignalHandler`, `InfoSignalHandler`, `FileToRemoveList`, `CleanupOnSignal`, `AddSignalHandler`, `PrintStackTrace`, `PrintStackTraceOnErrorSignal`; signal sets `IntSigs`, `KillSigs`, `InfoSigs`; `ENABLE_BACKTRACES`, `HAVE_SIGALTSTACK`, platform backtrace branches.
- Dependencies: POSIX `sigaction/sigprocmask/sigaltstack`, `backtrace`/`_Unwind_Backtrace`, `dl_iterate_phdr`/`dladdr`, `ManagedStatic`, LLVM demangling and symbolizer helpers.
- Integration role: central crash/interrupt infrastructure for many LLVM tools, including temporary-file cleanup and developer-oriented stack dumps.
- Risks: signal-safety constraints dominate design; some operations are only “best effort” safe; handler registration and cleanup can race with signal delivery; platform-specific re-raise logic is complex, especially Linux siginfo preservation and S/390 quirks.
- Study note: the comments are part of the implementation contract here; they explain why atomics, no allocation in handlers, and alt-stack setup matter.

## `sources/llvm-project/llvm/lib/Support/Unix/Threading.inc`
- Purpose: Unix threading support for thread creation/join/detach, IDs, names, priorities, and host CPU/core discovery.
- Important symbols/config: `llvm_execute_on_thread_impl`, `llvm_thread_*`, `get_threadid`, `set_thread_name`, `get_thread_name`, `set_thread_priority`, `computeHostNumHardwareThreads`, `computeHostNumPhysicalCores`, `get_physical_cores`.
- Dependencies: `pthread`, many OS-specific thread ID/name APIs, Linux/FreeBSD affinity APIs, `/proc/cpuinfo` parsing on x86 Linux.
- Integration role: backend for LLVM’s thread abstraction and scheduler-related introspection.
- Risks: strong platform divergence; `get_cpus()` currently returns `1` and `get_thread_affinity_mask()` is unimplemented with `llvm_unreachable`, so callers must avoid assuming full affinity support here; name truncation keeps suffixes, not prefixes.
- Study note: physical-core counting is heuristic and platform-specific; hardware-thread count and physical-core count are intentionally separate concepts.

## `sources/llvm-project/llvm/lib/Support/Unix/Unix.h`
- Purpose: shared Unix support header collecting common includes plus small helpers for error formatting and time conversions.
- Important symbols: `MakeErrMsg`, `ReportErrnumFatal`, `sys::{toDuration,toTimeSpec,toTimeVal}`.
- Dependencies: LLVM error/reporting utilities, POSIX time/process headers, `dlfcn.h`, `fcntl.h`.
- Integration role: common utility layer included by multiple Unix backend `.inc` files to avoid repeating low-level helpers.
- Risks: `MakeErrMsg` returns `true` regardless of content, so it is designed for side-effect-style use; time conversion helpers assume the passed `TimePoint` precision/epoch semantics are already correct.
- Study note: this header is intentionally lightweight but widely shared, so helper behavior propagates broadly.

## `sources/llvm-project/llvm/lib/Support/Unix/Watchdog.inc`
- Purpose: minimal Unix `Watchdog` implementation using process `alarm`.
- Important symbols/config: `Watchdog::{Watchdog,~Watchdog}`, guarded by `HAVE_UNISTD_H`.
- Dependencies: `alarm(2)`.
- Integration role: provides a simple timeout mechanism for code using the `Watchdog` abstraction on Unix.
- Risks: `alarm` is process-global, so multiple watchdog-like users can interfere with each other; destructor always cancels the outstanding alarm.
- Study note: this is intentionally tiny and only suitable where process-wide alarm semantics are acceptable.

## `sources/llvm-project/llvm/lib/Support/Valgrind.cpp`
- Purpose: bridge between LLVM and Valgrind, with compile-time fallback stubs.
- Important symbols/config: `llvm::sys::{RunningOnValgrind,ValgrindDiscardTranslations}`, `HAVE_VALGRIND_VALGRIND_H`.
- Dependencies: optional `<valgrind/valgrind.h>`.
- Integration role: lets runtime code, especially executable-memory logic, notify Valgrind about code translation invalidation.
- Risks: when Valgrind headers are unavailable, behavior silently becomes no-op/false; callers must treat this API as advisory.
- Study note: `ValgrindDiscardTranslations` is consumed by `Memory::InvalidateInstructionCache` to keep dynamic code execution tooling coherent.

## `sources/llvm-project/llvm/lib/Support/VersionTuple.cpp`
- Purpose: formatting, parsing, and major-version replacement for `VersionTuple`.
- Important symbols: `VersionTuple::getAsString`, `operator<<`, `VersionTuple::tryParse`, `VersionTuple::withMajorReplaced`, internal `parseInt`.
- Dependencies: `StringRef`, `raw_ostream`, `std::optional`.
- Integration role: shared value-type logic for LLVM components that need structured dotted version numbers.
- Risks: parser accepts only purely numeric dot-separated components; `build` and `subbuild` are range-limited (`< 1024*1024`, `< 1024`); `parseInt` uses `assert(value == 0)`.
- Study note: `tryParse` returns `false` on success and `true` on failure, so callers need to watch the inverted convention.
