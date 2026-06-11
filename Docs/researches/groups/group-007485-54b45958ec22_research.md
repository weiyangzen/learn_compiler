## `sources/perfetto/src/base/string_utils.cc`
Core string helper implementation for Perfetto base: prefix/suffix tests, splitting/joining, ASCII-only case folding, locale-stable numeric formatting/parsing helpers, UTF-8 sanitization, Windows wide/UTF-8 conversion, bounded `SprintfTrunc`, and `FindLineWithOffset`. Key dependencies are `perfetto/ext/base/string_utils.h`, build flags, logging/check macros, and libc/Win32 APIs; integration role is “leaf utility” reused by parsing, diagnostics, path/socket helpers, and test infra. Main risks/study points: locale-sensitive behavior is explicitly avoided only in some paths (`StrToD`, manual case mapping), `SplitString` drops empty tokens, `CheckAsciiAndRemoveInvalidUTF8` returns `true` only for pure ASCII and otherwise rewrites `output`, and Win32 conversions reject empty input.

## `sources/perfetto/src/base/string_utils_unittest.cc`
Exhaustive gTest coverage for string utility contracts, including numeric parsing edge cases, hex formatting, whitespace trimming, substring helpers, UTF-8 filtering, `SprintfTrunc`, `StackString`, and `FindLineWithOffset`. It validates cross-platform expectations rather than implementation internals, so it is the best guide for intended semantics such as accepting negative text for unsigned parses, dropping empty split fields, and treating newline offsets as invalid in `FindLineWithOffset`. Risk/study note: `StringViewToDouble` tests are intentionally disabled due to Clang `from_chars(double)` support gaps, signaling portability pressure in future parser changes.

## `sources/perfetto/src/base/string_view.cc`
This file exists only to provide the out-of-line definition of `constexpr size_t StringView::npos`, with compiler-warning suppression for clang-cl/GCC-family compilers. Integration-wise it is ABI/linkage support for the header-defined `StringView` type. Risk is low; the key study point is that the implementation is intentionally minimal because most behavior lives inline in the header.

## `sources/perfetto/src/base/string_view_splitter.cc`
Implements incremental tokenization over `base::StringView` without allocating, supporting nested splitters and configurable empty-token handling. Important symbols are the two constructors, `Initialize`, `Next`, and `EmptyTokenMode`; dependencies are `StringView`, logging macros, and move semantics. Risks/study notes: default behavior collapses repeated delimiters and strips leading/trailing empties, `ALLOW_EMPTY_TOKENS` only changes iteration semantics and not storage ownership, and nested use depends on referenced parent token lifetime.

## `sources/perfetto/src/base/string_view_splitter_unittest.cc`
Behavioral test matrix for `StringViewSplitter`, covering empty input, repeated delimiters, embedded NULs, NUL delimiter splitting, nested splitting, and explicit empty-token mode. Integration value is strong because it documents that `StringViewSplitter` treats `StringView` as length-aware binary-safe data, not C strings. Study point: default mode deliberately suppresses empty tokens even for NUL-delimited buffers, while `ALLOW_EMPTY_TOKENS` preserves interior empties only where iteration reaches them.

## `sources/perfetto/src/base/string_view_unittest.cc`
Tests `StringView` comparison, hashing, case-insensitive helpers, `find/rfind`, `substr`, prefix/suffix checks, and ordering operators. The large hash-collision test shows `Hash()` is expected to be strong enough for dense unordered containers, which matters for ABI-visible behavior if hash changes. Risk/study notes: tests rely on zero-length views over invalid pointers being safe, and they define exact semantics for empty-string searches to match `std::string`.

## `sources/perfetto/src/base/subprocess.cc`
Common, platform-agnostic `Subprocess` pieces: move operations, destructor cleanup, synchronous `Call`, and command-string rendering. Important symbols are `Subprocess::Args`, `MovableState`, `Call`, and RAII kill-on-destruction semantics; platform-specific execution is delegated to `subprocess_posix.cc`/`subprocess_windows.cc`. Risk/study point: move construction manually reconstructs the moved-from object and assumes layout parity with a tuple via `static_assert`, so header changes to member layout are sensitive.

## `sources/perfetto/src/base/subprocess_posix.cc`
POSIX backend for `Subprocess`: `fork`/`exec`, fd remapping, environment/argv setup, optional test entrypoint, nonblocking stdin/stdout pipe handling, `wait4` resource accounting, timeout polling, and signal-based termination. Dependencies include POSIX process APIs, `Pipe`, `time`, logging, and build flags for Linux/Android/Apple/FreeBSD/QNX. Major risks/study points: child path must avoid heap allocation after `fork`, fd-closing loop is fixed at `0..511`, stdout and stderr are merged into one pipe, stdin writer intentionally keeps the read end open in parent to avoid `SIGPIPE`, and async process-exit detection depends on the helper thread plus pipe protocol.

## `sources/perfetto/src/base/subprocess_unittest.cc`
Cross-platform contract tests for `Subprocess`, covering bad exec paths, stdout/stderr routing, stdin modes, large I/O, timeouts, destructor kill, move semantics, polling/wait behavior, and POSIX-only lambda entrypoints/fd preservation. Integration role is regression protection for subtle lifecycle and deadlock scenarios, especially around stalled stdin writes and process exit races. Study point: tests show output ordering is only what the merged pipe produces, not separately timestamped streams.

## `sources/perfetto/src/base/subprocess_windows.cc`
Windows backend for `Subprocess` using `CreateProcessA`, inherited handles, worker threads for stdin pumping and stdout/stderr draining, and `WaitForMultipleObjects` for process/output completion. Important symbols are `Start`, `StdinThread`, `StdoutErrThread`, `Wait`, and `Kill`; dependencies include Win32 process/handle APIs, `Pipe`, mutexes, and timing utilities. Risks/study notes: empty `exec_cmd` is invalid on Windows, environment override support is absent here, command quoting intentionally preserves PATH lookup behavior, and timeout semantics differ slightly because `Wait(0)` means wait forever in this file.

## `sources/perfetto/src/base/task_runner_benchmark.cc`
Google Benchmark workload comparing `UnixTaskRunner` and `LockFreeTaskRunner` under single-threaded chaining and bursty multi-threaded contention. Important symbols are synthetic `Rotate`/`Hash` workload and the two benchmark templates. Integration role is performance characterization, not correctness; study notes are that the benchmark intentionally mixes queue churn with moderate CPU work and uses `WaitableEvent` to synchronize posting bursts.

## `sources/perfetto/src/base/task_runner_unittest.cc`
Large typed test suite for both task-runner implementations, covering immediate/delayed ordering, cross-thread posting, fd watches, fairness, idleness, rerun behavior, stress, and several lock-free-runner-specific allocator/hash properties. This file effectively defines the required TaskRunner contract for alternate implementations. Risks/study points: tests assume deterministic FIFO semantics for same-time queued tasks, fd-watch behavior is expected to be fair and non-starving, and `IsIdleForTesting` must account for pending fd events as well as queued closures.

## `sources/perfetto/src/base/temp_file.cc`
Implements temp-file/temp-dir creation with per-OS temp directory selection, auto-unlink cleanup, and move semantics. Key symbols are `GetSysTempDir`, `TempFile::Create/CreateUnlinked/ReleaseFD/Unlink`, and `TempDir::Create`; dependencies include build flags, file utilities, and `string_utils` for suffix stripping. Risks/study points: Windows path generation uses `_mktemp_s` then `CreateFileA` for share flags, destructor cleanup is fatal-on-failure, and `ReleaseFD` also detaches path ownership by unlinking first.

## `sources/perfetto/src/base/temp_file_unittest.cc`
Tests temp file/dir lifecycle, move semantics, unlinked creation, and `ReleaseFD` behavior. Integration role is validating RAII cleanup and the distinction between filesystem linkage and open-fd lifetime. Study note: Windows cannot safely probe closed fd writes like POSIX tests do, so some assertions are platform-guarded.

## `sources/perfetto/src/base/test/benchmark_main.cc`
Single-purpose benchmark entry point providing `BENCHMARK_MAIN()`. Integration role is build-system glue for benchmark targets; there is no repository-specific logic or notable risk beyond linking the Google Benchmark runtime.

## `sources/perfetto/src/base/test/status_matchers.h`
Header-only gMock matchers and macros for `base::Status` / `StatusOr<T>` assertions, plus `PrintTo` overloads for readable failures. Important symbols are `IsOk`, `IsError`, `EXPECT_OK`, `ASSERT_OK`, and `ASSERT_OK_AND_ASSIGN`; dependencies are status types and gTest/gMock. Risk/study point: `ASSERT_OK_AND_ASSIGN` evaluates `rhs` once via a generated temporary, but the fallback `decltype(rhs)::value_type{}` path assumes that nested alias exists.

## `sources/perfetto/src/base/test/test_task_runner.cc`
Implements `TestTaskRunner`, a higher-level testing wrapper around `MaybeLockFreeTaskRunner` that can run until idle, until checkpoints, or after simulated time advance. Key symbols are `RunUntilIdle`, `QuitIfIdle`, `RunUntilCheckpoint`, `CreateCheckpoint`, and `AdvanceTimeAndRunUntilIdle`. Risks/study notes: `Run()` is intentionally non-returning because it loops forever over underlying `Run()`, checkpoint failures are fatal, and all methods enforce single-threaded use via `ThreadChecker`.

## `sources/perfetto/src/base/test/test_task_runner.h`
Declares the `TestTaskRunner` utility and its testing-oriented extensions over the `TaskRunner` interface. Integration role is providing deterministic harness control for units that depend on asynchronous scheduling. Study point: implementation choice is `MaybeLockFreeTaskRunner`, so tests using this wrapper inherit whichever backend that typedef resolves to.

## `sources/perfetto/src/base/test/tmp_dir_tree.cc`
Implements `TmpDirTree`, a small RAII helper for assembling directory/file hierarchies under a temporary root and cleaning them in LIFO order. Dependencies are `TempDir`, file utils, and `ScopedFile`; integration role is test-fixture support for filesystem-heavy tests. Risk/study point: cleanup assumes files are removed before directories via the two stacks, so callers must register nested paths coherently.

## `sources/perfetto/src/base/test/tmp_dir_tree.h`
Declares `TmpDirTree`’s API: `path`, `AbsolutePath`, `AddDir`, `AddFile`, and `TrackFile`. It is pure test support with move/copy disabled and destructor-driven cleanup. Study point: comments make parent-directory creation the caller’s responsibility; there is no recursive mkdir behavior here.

## `sources/perfetto/src/base/test/utils.cc`
Implements `GetTestDataPath`, which resolves test assets relative to the current executable directory with a fallback to the provided path. Dependencies are executable-dir and file-existence helpers. Risk/study note: path resolution is heuristic (`../../` then same dir then raw path), so build layout changes can silently alter which file is found.

## `sources/perfetto/src/base/test/utils.h`
Declares `GetTestDataPath` and defines `EXPECT_DCHECK_DEATH` / `ASSERT_DCHECK_DEATH` macros that adapt to whether DCHECKs and death tests are enabled. Integration role is test portability scaffolding. Study point: in non-DCHECK builds these macros intentionally execute the statement without expecting death, preserving side effects.

## `sources/perfetto/src/base/test/vm_test_utils.cc`
Implements `vm_test_utils::IsMapped`, a platform-specific check for whether pages in a range are resident/mapped, using working-set APIs on Windows and `mincore` on POSIX variants. Dependencies include OS VM headers, page-size helpers, and logging. Risks/study notes: semantics are “currently mapped into process working set,” not merely addressable memory; platform branches differ materially, especially for Fuchsia/NaCl where the function returns `true` unconditionally.

## `sources/perfetto/src/base/test/vm_test_utils.h`
Declares `vm_test_utils::IsMapped`. Integration role is narrow test support for memory-mapping behavior. Study point: comment explicitly distinguishes mapped/resident state from allocation/accessibility, which is important when interpreting failures.

## `sources/perfetto/src/base/thread_checker.cc`
Implements lightweight thread-affinity checking by storing the creating thread ID and allowing explicit detach/rebind. Important symbols are `CurrentThreadId`, `CalledOnValidThread`, and `DetachFromThread`; dependencies are `pthread_self` or `GetCurrentThreadId`. Risk/study note: detached state is represented by a zero-initialized sentinel and `CalledOnValidThread` mutates state by reattaching on first use after detach.

## `sources/perfetto/src/base/thread_checker_unittest.cc`
Tests `ThreadChecker` basic validity, detach semantics, and copy behavior across threads. Integration role is specifying that copied checkers preserve the tracked thread until detached independently. Study point: detach is one-shot rebinding, not “allow any thread forever.”

## `sources/perfetto/src/base/thread_task_runner.cc`
Implements `ThreadTaskRunner`, which owns a dedicated worker thread running a `MaybeLockFreeTaskRunner`, with synchronous startup handshake and RAII shutdown/join. Important symbols are constructor startup synchronization, `RunTaskThread`, `PostTaskAndWaitForTesting`, and forwarding methods. Risks/study points: destructor always joins, move operations null out the source runner pointer, and initialization depends on posting an initializer task into the newly created runner before main thread proceeds.

## `sources/perfetto/src/base/thread_task_runner_unittest.cc`
Tests that `ThreadTaskRunner` starts live, keeps all tasks on one dedicated thread, preserves runner identity across moves, and destroys queued tasks on the worker thread. Integration role is regression coverage for ownership and destructor-thread affinity. Study point: the destructor-thread test relies on delayed task destruction semantics of `MaybeLockFreeTaskRunner`, which is a subtle lifecycle contract.

## `sources/perfetto/src/base/thread_utils.cc`
Platform-specific thread utility implementations present here are Fuchsia thread-id caching and Windows thread naming/getting via `SetThreadDescription`/`GetThreadDescription`, with UTF-8/wide conversion dependency on string utilities. Integration role is supplementing header/shared implementations for platforms lacking a generic path. Risk/study note: Windows APIs are resolved dynamically from `Kernel32.dll`, so naming support is optional and silently unavailable on older systems.

## `sources/perfetto/src/base/threading/BUILD.gn`
GN build description for the `threading` submodule. It defines a `source_set("threading")` exporting the public threading extension headers, plus a `perfetto_unittest_source_set("unittests")` tied to gTest/gMock and base test support. Study point: only `thread_pool.cc` is compiled into this target, so any new threading source needs explicit inclusion here.

## `sources/perfetto/src/base/threading/thread_pool.cc`
Simple fixed-size thread pool using a mutex, condition variable, `deque/list`-like pending queue, and cooperative shutdown. Important symbols are constructor thread spawn, destructor `quit_` broadcast, `PostTask`, and `RunThreadLoop`; integration role is a standalone parallel executor distinct from task runners. Risks/study points: destruction discards queued-but-unrun work once `quit_` is observed, worker loop checks `quit_` before draining queue, and `PERFETTO_NO_THREAD_SAFETY_ANALYSIS` suppresses static analysis around `unique_lock` usage.

## `sources/perfetto/src/base/threading/thread_pool_unittest.cc`
Tests thread-pool sequencing with one worker, parallel completion ordering with two workers, and a 128-thread stress case over 1024 tasks. Integration role is minimal contract coverage for ordering and eventual completion. Study point: tests do not define fairness or shutdown-drains-queue guarantees, matching the implementation’s intentionally simple semantics.

## `sources/perfetto/src/base/time.cc`
Implements wall-clock time, per-thread CPU time, sleep, initialization hooks, formatted local time, and timezone offset parsing with heavy Windows specialization. Dependencies include build flags, Win32 timing APIs or `usleep`, and `string_utils` for timezone parsing helpers. Major risks/study points: Windows x86/x64 thread CPU time uses a cached TSC frequency estimation path with warmup/priority manipulation, `GetTimeFmt` relies on local timezone state, and `GetTimezoneOffsetMins` parses `%z` output assuming `±HHMM` format.

## `sources/perfetto/src/base/time_unittest.cc`
Tests time conversion helpers, wall-vs-CPU-time sanity, and POSIX timezone-offset parsing via temporary `TZ` changes. Integration role is validating portable behavior boundaries rather than exact timer precision. Study point: timezone test documents reversed-sign `TZ` environment semantics and is intentionally limited to POSIX-like platforms.

## `sources/perfetto/src/base/unix_socket.cc`
Large cross-platform socket abstraction covering AF_UNIX/INET/INET6/VSOCK address parsing, socket creation/configuration, blocking/nonblocking toggling, fd passing on POSIX, timeout handling, event-driven `UnixSocket` lifecycle, peer credential capture, and optional inotify-based socket-creation watch. Important symbols include `SockaddrAny`, `MakeSockAddr`, `UnixSocketRaw`, `UnixSocket`, `GetSockFamily`, `GetNetAddrInfo`, and `WatchUnixSocketCreation`; dependencies span file utils, task runner, time, flags, Android properties, and many OS socket APIs. Main risks/study points: behavior diverges significantly by OS (especially Windows async events, POSIX fd passing, VSOCK support, Apple timeout quirks), `UnixSocket::Send` forces a blocking send even though the socket is otherwise event-driven, stdout-like event callbacks can be invalidated by `Shutdown` via weak pointers, and address parsing is strict/hand-rolled (`host:port`, `[ipv6]:port`, `vsock://cid:port`, `@abstract`).
