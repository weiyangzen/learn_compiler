## `sources/perfetto/src/base/http/http_server.cc`
- Purpose: small in-process HTTP/WebSocket server built on `UnixSocket`, with request parsing, CORS/origin filtering, keepalive, and RFC6455 handshake/frame handling.
- Important symbols: `HttpServer`, `HttpServerConnection`, `HttpRequest`, `HttpRequestHandler`; limits `kMaxPayloadSize` = 64 MiB and `kMaxRequestSize`; WebSocket opcodes and GUID constant.
- Dependencies: `UnixSocket`, `TaskRunner`, `PagedMemory`, `StringView`, string helpers, `Base64Encode`, `SHA1Hash`, endian helpers, Perfetto logging/check macros.
- Integration role: accepts TCP connections, buffers reads into page-backed memory, parses either HTTP requests or WebSocket frames, then delegates to `req_handler_->OnHttpRequest`, `OnWebsocketMessage`, and `OnHttpConnectionClosed`.
- Risks: parser is intentionally minimal and assumes simple header formatting (`name: value`, `col + 2`), ignores chunked transfer encoding, treats fragmented WebSocket messages as independent chunks, and mutates in-place receive buffer with `memmove`.
- Study notes: `UpgradeToWebsocket` enforces allowed origin, version `13`, 24-byte base64 nonce, and emits `Sec-WebSocket-Accept`; `SendResponseHeaders` auto-manages `Connection` and CORS headers; localhost special-cases dual IPv4/IPv6 bind.

## `sources/perfetto/src/base/http/http_server_unittest.cc`
- Purpose: end-to-end tests for HTTP server behavior using real sockets and `TestTaskRunner`.
- Important symbols: `MockHttpHandler`, helper client `HttpCli`, fixture `HttpServerTest`.
- Dependencies: `UnixSocketRaw`, gMock, `TestTaskRunner`, string helpers, live loopback connection to port `5127`.
- Integration role: validates request parsing, response formatting, connection-close callbacks, keepalive sequencing, CORS/origin policy, and WebSocket handshake/message exchange.
- Risks/coverage gaps: tests mostly cover happy-path formatting and selected failures; no explicit coverage for malformed headers, oversized bodies, partial frame assembly, or unsupported opcodes.
- Study notes: WebSocket test sends a captured masked text frame and checks binary server responses (`SendWebsocketMessage` uses opcode binary, so reply starts `0x82`).

## `sources/perfetto/src/base/http/sha1.cc`
- Purpose: standalone SHA-1 implementation used by HTTP/WebSocket code.
- Important symbols: internal `SecureHashAlgorithm`, helpers `BSwap32`, `f`, `S`, `K`, exported overloads `SHA1Hash(const void*, size_t)` and `SHA1Hash(const std::string&)`.
- Dependencies: only standard headers plus public `sha1.h`; no external crypto library.
- Integration role: computes WebSocket handshake digest from `Sec-WebSocket-Key + GUID`.
- Risks: shared mutable state is only per-instance, so thread-safe if callers use separate objects; implementation is SHA-1 by design, acceptable here for protocol compatibility but not for modern security use.
- Study notes: `Final()` byte-swaps digest words to network order; `Update()` tracks bit length in `l`; padding follows FIPS 180-3.

## `sources/perfetto/src/base/http/sha1_unittest.cc`
- Purpose: validates SHA-1 implementation against standard known-answer vectors.
- Important symbols: single `SHA1Test.Hash`.
- Dependencies: gTest/gMock and `ElementsAreArray`.
- Integration role: regression guard for empty string, short input, long canonical vector, and 1,000,000-byte input.
- Risks/coverage gaps: no incremental-update API tests because only one-shot public API is exposed here.
- Study notes: vectors match standard SHA-1 examples, so this file is the main correctness evidence for `sha1.cc`.

## `sources/perfetto/src/base/intrusive_list.cc`
- Purpose: core list-node operations for an intrusive singly-fronted doubly-linked list implementation.
- Important symbols: `perfetto::base::internal::ListOps::{PushFront, PopFront, Erase}`.
- Dependencies: `IntrusiveListNode` layout from public header and Perfetto debug checks.
- Integration role: hidden backend for templated `IntrusiveList` container; manipulates embedded nodes without allocation.
- Risks: `Erase` does not clear removed node links, so reusing/erasing the same node twice would rely on higher-level discipline; `size_` correctness depends on callers not inserting the same node multiple times.
- Study notes: list tracks only `front_` and size, so no O(1) push-back/tail access is visible here.

## `sources/perfetto/src/base/intrusive_list_unittest.cc`
- Purpose: behavior tests for intrusive list API and iteration.
- Important symbols: test `Person` with `Traits::node_offset()`, fixture `IntrusiveListTest`.
- Dependencies: public intrusive list API and gTest iteration assertions.
- Integration role: proves node-offset trait contract, front/pop semantics, erase from middle/head/tail, `empty`, `size`, iterator progression, and range-for compatibility.
- Risks/coverage gaps: no negative tests for duplicate insertion or erasing absent nodes; no const/move behavior tests.
- Study notes: equality is value-based on `name`, but storage is external objects, reinforcing non-owning container semantics.

## `sources/perfetto/src/base/intrusive_tree.cc`
- Purpose: red-black tree balancing/removal primitives for intrusive ordered tree container.
- Important symbols: rotations, `RBInsertColor`, `RBRemove`, `RBRemoveColor`, `RBNext`; node color enum and parent/left/right links come from header.
- Dependencies: none beyond `intrusive_tree.h`.
- Integration role: low-level algorithmic engine behind templated `IntrusiveTree`.
- Risks: algorithm assumes valid RB-tree invariants and non-null sibling paths in some branches; no augmentation logic is enabled despite commented hooks, so callers must not expect subtree metadata maintenance.
- Study notes: deletion path copies whole `RBNode` state via `*elm = *old`, then repairs surrounding parent/child pointers.

## `sources/perfetto/src/base/intrusive_tree_unittest.cc`
- Purpose: correctness tests for intrusive RB-tree API against direct expectations and `std::set`.
- Important symbols: `Person` traits with key extraction, `IdEntry` for randomized golden comparison.
- Dependencies: `FnvHash`, `<set>`, random engine, gTest typed expectations.
- Integration role: verifies insertion, duplicate rejection, `Find`, iterator order, removal by iterator/object/key, `Size`, and long randomized equivalence with `std::set`.
- Risks/coverage gaps: no explicit balancing invariant checks, but in-order comparisons against `std::set` catch many structural regressions.
- Study notes: `Golden` test stores nodes externally in a vector, matching intrusive ownership expectations.

## `sources/perfetto/src/base/lock_free_task_runner.cc`
- Purpose: multi-producer/single-consumer task runner using slab-based lock-free immediate-task queue plus delayed tasks and FD watches.
- Important symbols: `LockFreeTaskRunner`, nested `Slab`, `PostTask`, `Run`, `PopTaskRecursive`, `PostDelayedTask`, FD watch methods, wakeup event, refcount buckets.
- Dependencies: platform polling (`poll`/`WaitForMultipleObjects`), time utilities, watchdog guard, platform handles, atomics, bit helpers.
- Integration role: central async execution primitive intended to accept tasks from other threads while running tasks on a designated thread, also multiplexing delayed tasks and descriptor readiness.
- Risks: concurrency model is subtle; correctness relies on `tail_` recheck plus slab refcount buckets before deletion. Comments explicitly document races around tail replacement and shutdown. Delayed tasks are current-thread-only.
- Study notes: fairness policy pops at most one immediate and one delayed task per loop before polling; UNIX marks watched fds negative while callback task is pending, Windows tracks `pending` in metadata.

## `sources/perfetto/src/base/log_ring_buffer.h`
- Purpose: fixed-size, non-allocating ring buffer for recent log lines, optimized for crash reporting.
- Important symbols: `LogRingBuffer`, constants `kLogRingBufEntries = 8`, `kLogRingBufMsgLen = 256`, methods `Append` and `Read`.
- Dependencies: atomics, `StringView`, thread-race annotations, `snprintf`.
- Integration role: used by logging subsystem to retain the last few formatted messages for fatal/crash dumps.
- Risks: append/read are intentionally only partially synchronized; concurrent writers beyond ring capacity can mix contents, but design prioritizes bounded behavior over strict consistency.
- Study notes: `Read` sanitizes non-printable characters to `?` and always NUL-terminates output.

## `sources/perfetto/src/base/logging.cc`
- Purpose: runtime log formatting, callback dispatch, stderr/logcat emission, optional crash-log ring buffer serialization.
- Important symbols: global callback `g_log_callback`, `LogMessage`, `SetLogMessageCallback`, optional `MaybeSerializeLastLogsForCrashReporting`, ANSI color constants.
- Dependencies: build flags, time, crash keys, `StringView`, string utils, `LogRingBuffer`, Android abort-message API, optional debug-crash constructor hook.
- Integration role: base logging backend for the repository; also packages pre-crash context by combining crash keys and recent logs.
- Risks: callback path bypasses default printing/ring-buffer append entirely; formatting uses dynamic growth up to 128 KiB; crash serialization is intentionally racy if multiple threads fatal concurrently.
- Study notes: filename/line column is fixed-width with left truncation; color output is disabled on Windows/WASM/Chromium builds.

## `sources/perfetto/src/base/logging_unittest.cc`
- Purpose: tests logging callback behavior, ring-buffer semantics, and crash-key serialization helpers.
- Important symbols: `g_last_line`, `LogRingBufferTest`, `CrashKeysTest`.
- Dependencies: `logging.h`, crash keys, `LogRingBuffer`, threading primitives for concurrent append test.
- Integration role: validates callback override, ring-buffer readback/truncation/wrapping, multi-thread writer tolerance, and crash-key set/clear/scoped behavior.
- Risks/coverage gaps: does not assert actual stderr formatting or Android/logcat paths.
- Study notes: concurrent ring-buffer test expects unordered presence of one line per thread, matching deliberately weak ordering guarantees.

## `sources/perfetto/src/base/metatrace.cc`
- Purpose: global metatracing enable/disable state and lock-free record ring buffer management.
- Important symbols: atomics `g_enabled_tags`, `g_enabled_timestamp`; `RingBuffer::{Reset, AppendNewRecord, IsOnValidTaskRunner}`; internal heap-allocated `Delegate`.
- Dependencies: `TaskRunner`, time utilities, thread annotations, `metatrace.h`.
- Integration role: captures lightweight internal tracing records and schedules a read callback once buffer reaches half capacity.
- Risks: on overrun, writers intentionally race into `bankruptcy_record_`; correctness depends on readers respecting iterator protocol and task-runner affinity when enabled.
- Study notes: `Enable` installs read callback/task runner only if currently disabled; `AppendNewRecord` posts at most one pending read task via `read_task_queued_`.

## `sources/perfetto/src/base/metatrace_unittest.cc`
- Purpose: exercises tag filtering, iterator/read semantics, overrun handling, interleaved reads/writes, and thread races.
- Important symbols: fixture `MetatraceTest`, mocked `ReadCallback`.
- Dependencies: `TestTaskRunner`, threads, atomics, metatrace public API.
- Integration role: main specification for metatrace buffering semantics, especially partial draining and asynchronous read scheduling.
- Risks/coverage gaps: depends on internal iterator details and benign-race annotations; timing-sensitive tests may be brittle on slow/weakly ordered environments.
- Study notes: tests explicitly verify timestamps spanning two days and 32-bit thread IDs, showing packed record fields support those ranges.

## `sources/perfetto/src/base/murmur_hash_unittest.cc`
- Purpose: minimal sanity check for Murmur hash byte hashing on `StringView`.
- Important symbols: `MurmurHashTest.StringView`.
- Dependencies: `murmur_hash.h`, `StringView`, gTest.
- Integration role: only visible guarantee here is that distinct small strings hash differently.
- Risks/coverage gaps: no fixed vectors, avalanche properties, seed behavior, or collision/distribution tests.
- Study notes: this file is a smoke test, not a full specification.

## `sources/perfetto/src/base/no_destructor_unittest.cc`
- Purpose: validates `NoDestructor<T>` lifetime behavior.
- Important symbols: `SetFlagOnDestruct`, `NonTrivial`.
- Dependencies: `no_destructor.h`, vectors, unique_ptr, gTest.
- Integration role: ensures wrapped objects skip automatic destruction and still support non-trivial constructors/member access.
- Risks/coverage gaps: manual destructor call in test is specifically to placate leak sanitizer, not normal usage guidance.
- Study notes: confirms `ref()` exposes mutable underlying object.

## `sources/perfetto/src/base/paged_memory.cc`
- Purpose: page-aligned guarded allocation wrapper with optional lazy commit tracking and advisory discard.
- Important symbols: `PagedMemory::Allocate`, move operations, destructor, `AdviseDontNeed`, `EnsureCommitted`; helpers `RoundUpToSysPageSize`, `GuardSize`.
- Dependencies: OS virtual memory APIs (`mmap/mprotect/munmap` or `VirtualAlloc/VirtualFree`), sanitizer/container annotations, build flags, logging checks.
- Integration role: used by components needing large bounded buffers with guard pages, e.g. HTTP receive buffers.
- Risks: guard pages and commit behavior are platform-dependent; Windows path reserves outer region then commits selectively, while non-Windows mostly relies on on-demand paging. Move ctor delegates through assignment in an unusual but valid pattern.
- Study notes: allocation returns usable pointer offset one page past base; destructor subtracts guard size to free full region.

## `sources/perfetto/src/base/paged_memory_unittest.cc`
- Purpose: platform-aware tests for allocation, lazy commit, discard advice, guard pages, and failure-on-OOM path.
- Important symbols: `PagedMemoryTest` cases `Basic`, `SubPageGranularity`, `Uncommitted`, `GuardRegions`, `Unchecked`.
- Dependencies: build flags, VM inspection helpers, death tests, `setrlimit` on supported Unix.
- Integration role: documents intended cross-platform semantics: zero-initialization, page alignment, optional mapping laziness, and crash on guard-region access.
- Risks/coverage gaps: many cases are platform/sanitizer gated, so coverage varies substantially by build.
- Study notes: Linux/Android tests distinguish mapped-vs-resident behavior via `vm_test_utils::IsMapped`.

## `sources/perfetto/src/base/periodic_task.cc`
- Purpose: reusable periodic/one-shot scheduling helper atop `TaskRunner`, optionally suspend-aware via `timerfd`.
- Important symbols: `PeriodicTask::{Start, Reset, PostNextTask, RunTaskAndPostNext, ResetTimerFd}`, `Args`, helper `GetNextDelayMs`, `CreateTimerFd`.
- Dependencies: `TaskRunner`, wall/boot time, weak pointers, file descriptor watch support, `timerfd` on supported platforms.
- Integration role: abstracts repeated scheduling and phase alignment; falls back to `PostDelayedTask` when kernel timers are unavailable or fail.
- Risks: dual scheduling modes complicate lifecycle; generation counter and weak pointer are critical to avoid stale callbacks after reset/destroy. `GetNextDelayMs` aligns repeating tasks to wall-clock modulo period.
- Study notes: `start_first_task_immediately` runs callback synchronously in `Start`, independent of timer setup.

## `sources/perfetto/src/base/periodic_task_unittest.cc`
- Purpose: tests both delayed-task and timerfd-backed modes, reset/restart semantics, destruction safety, fallback behavior, and immediate-start option.
- Important symbols: `PeriodicTaskTest` cases around callback counts and checkpoints.
- Dependencies: `TestTaskRunner`, optional `dup2` and `/dev/null` on Linux/Android.
- Integration role: verifies that lifecycle guards (`generation_`, weak pointers) prevent duplicate callbacks after reset/destroy/restart.
- Risks/coverage gaps: timerfd behavior is emulated partly by sleeping; timing-sensitive tests may depend on environment speed.
- Study notes: fallback test intentionally corrupts timerfd by replacing it with `/dev/null`, forcing the read path to downgrade to delayed-task mode.

## `sources/perfetto/src/base/pipe.cc`
- Purpose: cross-platform anonymous pipe creation wrapper with optional nonblocking endpoints.
- Important symbols: `Pipe::Create`, `rd`, `wr`, `Flags` (`kBothBlock`, `kBothNonBlock`, etc.).
- Dependencies: `pipe`/`fcntl` on Unix, `CreatePipe` on Windows, `ScopedPlatformHandle`, build flags, logging checks.
- Integration role: utility for intra-process signaling and I/O abstractions elsewhere in base/runtime code.
- Risks: Windows supports only blocking mode here; nonblocking configuration is Unix-only. Error handling is fatal rather than status-returning.
- Study notes: Unix path also sets `FD_CLOEXEC` on both ends.

## `sources/perfetto/src/base/regex/BUILD.gn`
- Purpose: GN component definition for regex abstraction and optional backend headers.
- Important symbols/config: `perfetto_component("regex")`, source list, feature gates `enable_perfetto_re2` and `enable_perfetto_pcre2`, public deps exposing base/ext headers and backend libraries.
- Dependencies: `perfetto.gni`, `perfetto_component.gni`, default deps, optional `re2` and `pcre2` GN targets.
- Integration role: build-time switchboard controlling which backend adapters are compiled and linked.
- Risks: backend availability is split between GN variables and C++ build flags; mismatches would surface as compile/link issues.
- Study notes: backend adapter headers are listed as sources because implementation is mostly header-only.

## `sources/perfetto/src/base/regex/regex.cc`
- Purpose: backend-agnostic `Regex` wrapper with runtime API and compile-time backend selection.
- Important symbols: backend-selection macro chain, `RegexImpl`, `Regex::{Create, CreateOrCheck, GlobalReplace, FullMatch, PartialMatch, PartialMatchAll}`, `CopyableRegex`.
- Dependencies: build flags, optional runtime flag `PERFETTO_FLAGS_USE_PCRE2`, selected backend header, `StatusOr`, logging checks.
- Integration role: stable public regex API that hides backend choice and provides copyable wrapper by recompiling from stored pattern/case sensitivity.
- Risks: `PartialMatchIterator` advances by one byte on empty matches, which avoids infinite loops but can split UTF-8 code units if patterns operate on multibyte text; copy assignment explicitly destroys/reconstructs object.
- Study notes: preference order is forced-std, then PCRE2 when both compiled and runtime flag enabled, then RE2, else std::regex.

## `sources/perfetto/src/base/regex/regex_benchmark.cc`
- Purpose: microbenchmarks comparing regex backends across compile/match/replace scenarios.
- Important symbols: templated benchmarks for `PartialMatch`, `FullMatch`, grouped matches, `GlobalReplace`, long-input scan, and compile cost.
- Dependencies: Google Benchmark, public regex API plus direct backend headers, optional RE2/PCRE2 build flags.
- Integration role: performance comparison harness for backend selection or regression tracking.
- Risks: benchmarks are synthetic and backend-specific setup cost is inside/outside loops depending on case; no correctness checking beyond `PERFETTO_CHECK(re.ok())`.
- Study notes: std backend is always benchmarked; RE2/PCRE2 cases compile conditionally.

## `sources/perfetto/src/base/regex/regex_pcre2.h`
- Purpose: header-only PCRE2 backend implementing the `Regex` backend contract.
- Important symbols: RAII deleters, `ScopedPcre2Code`, `ScopedPcre2MatchData`, `RegexPcre2::{Create, GlobalReplace, FullMatch, PartialMatch, SearchWithOffset}`, `FillGroups`.
- Dependencies: PCRE2 C API, `StatusOr`, unique_ptr.
- Integration role: optional Android-oriented backend with JIT compile attempt and richer regex engine than std/RE2 in some cases.
- Risks: `match_data_` is mutable shared state on the regex object, so concurrent matching on the same `RegexPcre2` instance is not thread-safe from visible code; failed substitutions fall back to returning original input string.
- Study notes: `Create` treats JIT failure as non-fatal; `FillGroups` inserts empty `string_view` for unmatched optional captures.

## `sources/perfetto/src/base/regex/regex_re2.h`
- Purpose: header-only RE2 backend adapter.
- Important symbols: `RegexRe2::{Create, GlobalReplace, FullMatch, PartialMatch, SearchWithOffset}`, mutable cached `groups_`.
- Dependencies: RE2 and Abseil string_view type compatibility, `StatusOr`.
- Integration role: preferred non-Android high-performance backend when compiled in.
- Risks: like PCRE2/std backends here, mutable cached capture storage makes one regex instance non-obviously unsafe for concurrent group-producing calls.
- Study notes: `Create` disables RE2 logging and pre-sizes capture vector to `NumberOfCapturingGroups() + 1`.

## `sources/perfetto/src/base/regex/regex_std.h`
- Purpose: header-only std::regex backend adapter using ECMAScript syntax.
- Important symbols: `RegexStd::{Create, GlobalReplace, FullMatch, PartialMatch, SearchWithOffset}`, mutable `std::cmatch match_data_`, `FillGroups`.
- Dependencies: `<regex>`, `StatusOr`.
- Integration role: fallback backend and explicit opt-out path via `PERFETTO_REGEX_FORCE_STD`.
- Risks: `Create` does not catch `std::regex_error`, so invalid patterns may throw unless handled elsewhere; mutable `match_data_` also implies shared-instance thread unsafety.
- Study notes: ECMAScript mode is chosen specifically to support Perl-style shorthands like `\d`, `\w`, `\s`.

## `sources/perfetto/src/base/regex/regex_unittest.cc`
- Purpose: typed correctness suite across all compiled backends plus wrapper-level API tests.
- Important symbols: `BackendTraits`, `RegexBackendTest`, `RegexTest`, `CopyableRegexTest`.
- Dependencies: backend headers, build flags, gTest typed tests.
- Integration role: enforces backend contract parity for matching, groups, shorthands, case-insensitive mode, caret semantics, offset search, iterator API, move/copy wrappers.
- Risks/coverage gaps: no explicit invalid-pattern tests and no concurrent-use tests, so backend exception/status behavior and thread-safety are not specified here.
- Study notes: wrapper tests validate that `CopyableRegex` recreates equivalent regex from stored pattern/settings instead of sharing impl.

## `sources/perfetto/src/base/rt_mutex.cc`
- Purpose: platform-specific real-time mutex implementations: Linux PI futex and POSIX priority-inheritance mutex.
- Important symbols: `internal::RtFutex::{LockSlowpath, TryLockSlowpath, UnlockSlowpath}` and `internal::RtPosixMutex`.
- Dependencies: futex syscalls on Linux, pthread priority inheritance APIs, build flags, logging/fatal macros.
- Integration role: backend for `perfetto/ext/base/rt_mutex.h`, allowing code to request priority-inheritance locking where supported.
- Risks: availability is highly platform/API dependent; futex path fatals on unexpected errno, and Android API < 28 is compile-time rejected for POSIX PI mutex.
- Study notes: `TryLockSlowpath` treats `EBUSY` and `EDEADLK` as simple failure for futex PI locks.

## `sources/perfetto/src/base/rt_mutex_benchmark.cc`
- Purpose: benchmark standard mutex vs available RT mutex implementations under no-contention and contention workloads.
- Important symbols: `BM_RtMutex_NoContention`, `BM_RtMutex_Contention`, helper `IsBenchmarkFunctionalOnly`.
- Dependencies: Google Benchmark, threads, random shuffle, `rt_mutex.h`.
- Integration role: performance characterization rather than correctness.
- Risks: contention benchmark accumulates `counter` across benchmark iterations, so reported `Iterations` is total work over all runs; workload includes string mutation/pointer chasing, not pure lock cost.
- Study notes: environment variable `BENCHMARK_FUNCTIONAL_TEST_ONLY` shortens contention duration to 1 ms for CI-style functional runs.

## `sources/perfetto/src/base/rt_mutex_unittest.cc`
- Purpose: typed tests for `std::mutex` and available RT mutexes to ensure API parity and basic memory-order semantics.
- Important symbols: typed suite `RtMutexTest`, name generator, test `AcquireReleaseSemantics`.
- Dependencies: `rt_mutex.h`, threads, gTest.
- Integration role: regression guard that custom mutexes behave like standard mutexes for lock/try_lock/unique_lock and visibility ordering.
- Risks/coverage gaps: acquire/release test is heuristic, not a formal memory-model proof; no priority-inheritance behavioral tests.
- Study notes: test suite includes `std::mutex` as reference baseline.

## `sources/perfetto/src/base/scoped_file_unittest.cc`
- Purpose: RAII wrapper tests for `ScopedFile`, `ScopedFstream`, and `ScopedDir`.
- Important symbols: helpers `OpenDevNull`, `MakeSecondFileDescriptor`; tests for reset, release, move ctor/assignment, fatal-on-double-close.
- Dependencies: platform file APIs, build flags, gTest death tests.
- Integration role: documents ownership transfer semantics and the invariant that RAII close failures are treated as serious bugs.
- Risks/coverage gaps: Windows cannot safely test double-close; stream-close verification is indirect.
- Study notes: `TEST_INVALID_CLOSE` is only enabled on non-Windows because invalid-handle close is harsher there.

## `sources/perfetto/src/base/scoped_mmap.cc`
- Purpose: RAII wrapper for read-only file mappings and inherited mmap ranges.
- Important symbols: `ScopedMmap::{FromHandle, reset, InheritMmappedRange}`, free functions `ReadMmapFilePart`, `ReadMmapWholeFile`, helper `OpenFileForMmap`.
- Dependencies: platform mmap APIs, `file_utils`, `ScopedPlatformHandle`, file-size helper.
- Integration role: convenience layer for mapping files without exposing OS-specific cleanup details.
- Risks: only read-only mapping paths are visible; `ReadMmapWholeFile` rejects sizes that do not fit in `size_t`; unsupported platforms return invalid mappings without opening files.
- Study notes: Windows path avoids `base::OpenFile` because that helper would take an exclusive lock.

## `sources/perfetto/src/base/scoped_mmap_unittest.cc`
- Purpose: tests validity and cleanup of partial/whole-file mappings and inherited external mappings.
- Important symbols: fixture `ScopedMmapTest`.
- Dependencies: temp directory helper, file utils, platform mmap APIs, gTest.
- Integration role: defines expected success/failure surface for missing files, one-byte files, partial maps, reset, and Linux/Android/Apple inherited ranges.
- Risks/coverage gaps: no writeability or large-file tests; many platforms are skipped entirely.
- Study notes: inherited-range test verifies wrapper can assume ownership of an already-created mmap after underlying file handle is closed.

## `sources/perfetto/src/base/scoped_sched_boost.cc`
- Purpose: scoped process scheduling boost manager for Linux/Android, stacking requested policies/priorities and restoring baseline on scope exit.
- Important symbols: internal singleton `ThreadMgr`, `SchedOsHooks::{SetSchedConfig, GetCurrentSchedConfig}`, `ScopedSchedBoost::Boost`, move operations, test reset hook.
- Dependencies: `sched_*`, `setpriority/getpriority`, build flags, `StatusOr`, thread checker.
- Integration role: converts logical `SchedPolicyAndPrio` requests into OS scheduler/nice settings, choosing the maximum requested boost among nested scopes.
- Risks: despite names, code comments say management is for the whole process (`pid 0`), not per-thread; invalid boost entries can remain queued until later recalculation prunes them. Linux/Android only; other platforms return errors.
- Study notes: `kSchedOther` uses negative nice as higher boost, while `kSchedFifo` maps directly to RT priority.

## `sources/perfetto/src/base/scoped_sched_boost_unittest.cc`
- Purpose: mock-based and optional Linux integration tests for scoped scheduling boost.
- Important symbols: `MockSchedOsHooks`, `ScopedSchedBoostTest`, integration fixture saving/restoring initial config.
- Dependencies: gMock, status matchers, real scheduler APIs for root/non-root integration tests.
- Integration role: validates ordering rules, nesting semantics, move behavior, ignoring invalid configs, and real syscall error propagation.
- Risks/coverage gaps: Linux integration requires privilege or intentionally checks permission failures; no multithread/process interaction tests.
- Study notes: ordering test shows all `SCHED_OTHER` boosts sort below all `SCHED_FIFO` boosts, with larger numeric priority stronger within each policy.

## `sources/perfetto/src/base/small_vector_unittest.cc`
- Purpose: behavioral tests for inline-storage vector semantics with move/copy-sensitive element type.
- Important symbols: `Obj` tracking construction/move/copy state, parameterized tests across sizes.
- Dependencies: `small_vector.h`, gTest parameterization.
- Integration role: specifies inline-capacity behavior, heap growth, move/copy constructors and assignments, and instance lifetime accounting.
- Risks/coverage gaps: no exception-safety tests; relies on global `g_instances`.
- Study notes: tests distinguish inline-capacity-preserving moves from heap-backed moves by checking `moved_into` flags and data pointers.

## `sources/perfetto/src/base/status.cc`
- Purpose: error-status construction and payload management implementation.
- Important symbols: `ErrStatus`, `Status::{GetPayload, SetPayload, ErasePayload}`.
- Dependencies: standard string/variadic formatting utilities.
- Integration role: foundational error type used by newer APIs like regex and scheduler helpers.
- Risks: `ErrStatus` grows buffer heuristically to accommodate differing `vsnprintf` semantics; payload mutation is ignored on `OkStatus`, so callers must not assume lazy transition to error.
- Study notes: payloads are stored as a small vector-like `std::vector` of `{type_url, payload}` pairs and linearly searched.

## `sources/perfetto/src/base/status_or_unittest.cc`
- Purpose: sanity tests for `StatusOr<T>` success and failure accessors.
- Important symbols: `StatusOrTest` cases on `int` and `std::vector<int>`.
- Dependencies: `status_or.h`, gTest.
- Integration role: demonstrates value, dereference, arrow, and status APIs.
- Risks/coverage gaps: no move-only types, no bad-access assertions, no copy/move behavior tests.
- Study notes: file is intentionally minimal and treats `StatusOr` mostly as ergonomic wrapper.

## `sources/perfetto/src/base/status_unittest.cc`
- Purpose: tests large formatted errors and status payload CRUD behavior.
- Important symbols: `StatusTest` cases around `HugeError`, payload set/get/erase/override.
- Dependencies: `status.h`, gTest.
- Integration role: validates dynamic formatting path in `ErrStatus` and semantics that payload ops on OK statuses are no-ops.
- Risks/coverage gaps: no tests for multiple erasures, payload ordering, or move/copy of status objects.
- Study notes: huge-error case uses 4096-byte message, directly exercising retry loop in `ErrStatus`.

## `sources/perfetto/src/base/string_splitter.cc`
- Purpose: destructive token iterator over mutable strings/buffers with optional empty-token retention and nested-splitting support.
- Important symbols: constructors from `std::string`, raw buffer, or outer splitter; `Initialize`; `Next`.
- Dependencies: `logging.h` for debug checks, mutable char access.
- Integration role: utility for low-allocation tokenization by replacing delimiters with `'\0'`.
- Risks: mutates input storage in place and assumes caller-provided buffers are writable; constructor from `std::string` forces terminal NUL by writing `next_[size-1] = '\0'` after sizing rules described in comments.
- Study notes: nested constructor scopes splitting to current token range only; `DISALLOW_EMPTY_TOKENS` skips repeated delimiters, `ALLOW_EMPTY_TOKENS` preserves them.

## `sources/perfetto/src/base/string_splitter_unittest.cc`
- Purpose: exhaustive behavior tests for string/buffer splitting, NUL delimiters, nesting, and empty-token mode.
- Important symbols: `StringSplitterTest` cases `StdString`, `CString`, `SplitOnNUL`, `NestedUsage`, `EmptyTokens`.
- Dependencies: gTest/gMock, vectors.
- Integration role: effectively serves as the detailed spec for edge cases like embedded NULs, trailing delimiters, repeated empty `Next()` calls, and nested tokenization.
- Risks/coverage gaps: no fuzzing or non-ASCII-specific tests, but edge-case surface is broad.
- Study notes: nested usage demonstrates three-level tokenization (`\n`, then space, then comma), confirming splitter can safely operate on tokens already NUL-separated by an outer splitter.
