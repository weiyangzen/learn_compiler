## `sources/perfetto/include/perfetto/ext/base/fnv_hash.h`
Purpose: header-only 64-bit FNV-1a hashing utilities for lightweight, non-cryptographic hashing. Important symbols: `FnvHasher` supports incremental `Update`, variadic `UpdateAll`, `Combine`, and `CreatePartial`; `FnvHash<T>` routes arithmetic types through FNV instead of `std::hash` to avoid poor integer distribution in open-addressing tables. Dependencies/integration: uses STL type traits and also recognizes Perfetto string-like types exposing `kHashable`, `data`, and `size`. Risks/study: arithmetic `Update(T)` hashes raw object bytes, so results depend on in-memory representation and are not a stable cross-ABI serialization hash.

## `sources/perfetto/include/perfetto/ext/base/getopt.h`
Purpose: portability shim so call sites include one getopt header regardless of platform. Important symbols/config: on Windows it re-exports names from `getopt_compat.h` into the global namespace; elsewhere it exports the system `<getopt.h>`. Integration role: keeps CLI code platform-agnostic while hiding Windows compatibility details. Risk: behavior differences still exist because Windows compatibility only implements the Perfetto-used subset.

## `sources/perfetto/include/perfetto/ext/base/getopt_compat.h`
Purpose: declares Perfetto’s minimal Windows `getopt`/`getopt_long` replacement. Important symbols: `option`, `optarg`, `optind`, `optopt`, `opterr`, `no_argument`, `required_argument`, plus `getopt` and `getopt_long`. Dependencies/integration: intended to be consumed indirectly via `base/getopt.h`, not directly. Risks/study: explicit limitations matter for CLI semantics: no `getopt_long_only`, no `optional_argument`, no argument reordering, and `option.flag`/`longindex` must be `nullptr`.

## `sources/perfetto/include/perfetto/ext/base/hash.h`
Purpose: defines Perfetto’s Abseil-style hash customization point via `PerfettoHashValue`. Important symbols: built-in `PerfettoHashValue` overloads for `std::optional`, `std::pair`, `std::tuple`, `std::unique_ptr`, and `std::shared_ptr`; `AlreadyHashed<T>` bypasses rehashing in unordered containers. Integration role: custom user types can opt into the Murmur-based hashing layer by defining a friend `PerfettoHashValue(H, const T&)`. Risk/study: pointer overloads hash addresses via `get()`, so identity rather than pointee contents is hashed.

## `sources/perfetto/include/perfetto/ext/base/http/BUILD.gn`
Purpose: GN target definition for the public HTTP helper headers. Important configuration: source set `http` exports `http_server.h` and `sha1.h`, with public dependency on `..:base`. Integration role: packages the HTTP headers as an include-level extension of Perfetto base utilities. Study note: this file shows the HTTP surface is intentionally small and header-oriented at this layer.

## `sources/perfetto/include/perfetto/ext/base/http/http_server.h`
Purpose: declares a small async HTTP/WebSocket server built on `UnixSocket` and `TaskRunner`. Important symbols: `HttpRequest`, `WebsocketMessage`, `HttpServerConnection`, `HttpRequestHandler`, and `HttpServer`; request header storage is fixed at `kMaxHeaders = 32`, and request/body/header string views borrow connection `rxbuf` memory only during callbacks. Dependencies/integration: uses `PagedMemory`, `StringView`, and socket event callbacks to parse HTTP requests, CORS preflight, and WebSocket frames. Risks/study: lifetime of parsed views is callback-scoped, WebSocket fragmentation preserves only byte stream semantics, and keepalive/CORS/origin checks are stateful and easy misuse points.

## `sources/perfetto/include/perfetto/ext/base/http/sha1.h`
Purpose: declares SHA-1 helpers for HTTP-related code, likely for WebSocket handshake support. Important symbols: `kSHA1Length`, `SHA1Digest`, and overloads of `SHA1Hash` for `std::string` and raw buffer. Integration role: exposes digest computation without showing implementation here. Risk/study: SHA-1 is acceptable for protocol compatibility but should not be treated as a modern security primitive.

## `sources/perfetto/include/perfetto/ext/base/intrusive_list.h`
Purpose: intrusive doubly linked list container with no per-node allocation. Important symbols: `internal::ListNode`, `internal::ListOps`, `IntrusiveListNode`, `IntrusiveList<T, ListTraits>`, and its single-pass `Iterator`; traits must provide `node_offset()`. Dependencies/integration: relies on `offsetof`-style layout knowledge and `PERFETTO_DCHECK` for defensive checks. Risks/study: correctness depends on stable object layout and caller discipline; nodes are embedded in elements, so lifetime/removal mistakes can corrupt the list.

## `sources/perfetto/include/perfetto/ext/base/intrusive_tree.h`
Purpose: intrusive red-black tree for ordered sets/maps without per-entry allocation. Important symbols: `internal::RBNode`, `RBInsertColor`, `RBRemove`, `RBNext`, `KeyCompare`, and template `IntrusiveTree<T, Traits>` with `Insert`, `Find`, and `Remove`; traits provide `KeyType`, `GetKey`, and `NodeOffset`. Dependencies/integration: can use either `Traits::CompareKey` or fallback `std::less`. Risks/study: this is layout-sensitive intrusive code; misuse of offsets, duplicate embedded nodes, or mutating keys after insertion would break invariants.

## `sources/perfetto/include/perfetto/ext/base/lock_free_task_runner.h`
Purpose: multi-producer/single-consumer task runner with lock-free immediate task posting. Important symbols/config: `LockFreeTaskRunner`, internal slab queue (`task_runner_internal::Slab`, `kSlabSize = 512`), refcount buckets (`kNumRefcountBuckets = 32`), delayed-task ordering via `FlatSet<DelayedTask>`, FD watch support, and `MaybeLockFreeTaskRunner` feature-select alias. Dependencies/integration: builds on `TaskRunner`, `EventFd`, `UnixTaskRunner` fallback, build flags, and platform-specific polling. Risks/study: concurrency correctness depends on publication via `tasks_written`, slab lifetime protection via bucketed refcounts, and single-consumer assumptions; this header is central for performance-sensitive scheduling and worth reading with the referenced design doc.

## `sources/perfetto/include/perfetto/ext/base/metatrace.h`
Purpose: low-overhead tracing of Perfetto’s own execution. Important symbols: global enable state `g_enabled_tags`/`g_enabled_timestamp`, `Record`, static `RingBuffer` with `kCapacity = 4096`, `TraceCounter`, `ScopedEvent`, and convenience macros `PERFETTO_METATRACE_SCOPED` / `PERFETTO_METATRACE_COUNTER`. Dependencies/integration: records are stored in a static ring buffer and drained later by higher layers outside `base/`; thread IDs and boot time come from base utilities. Risks/study: reader/writer protocol is subtle, overruns degrade correctness, timestamps are 48-bit deltas from enable time, and the half-full read-task contract is part of the design.

## `sources/perfetto/include/perfetto/ext/base/metatrace_events.h`
Purpose: defines stable metatrace tag, event, and counter IDs plus matching name tables. Important symbols/config: `Tags`, macro lists `PERFETTO_METATRACE_EVENTS` and `PERFETTO_METATRACE_COUNTERS`, generated `Events`, `Counters`, `kEventNames`, and `kCounterNames`. Integration role: this is explicit ABI for trace interpretation; comments warn IDs must only be appended, never reordered. Study note: many IDs are marked unused but retained for backward compatibility.

## `sources/perfetto/include/perfetto/ext/base/murmur_hash.h`
Purpose: main modern hashing layer using MurmurHash64A and an Abseil-style combiner API. Important symbols: `murmur_internal::MurmurHashMix`, `MurmurHashBytes`, float normalization helpers, `MurmurHashCombiner`, `MurmurHashCombine`, `MurmurHashValue`, and `MurmurHash<T>` with heterogeneous lookup support. Dependencies/integration: plugs into `PerfettoHashValue` from `hash.h`, supports built-ins, strings, enums, floats, and explicitly forbids pointer arguments in `Combine()` to catch misuse. Risks/study: it is a combiner, not a true streaming hash; float canonicalization handles `-0.0` and NaNs, and custom types must supply `PerfettoHashValue` or compilation fails.

## `sources/perfetto/include/perfetto/ext/base/no_destructor.h`
Purpose: inline storage wrapper that constructs `T` once and intentionally never runs `T`’s destructor. Important symbols: template `NoDestructor<T>` and `ref()` accessors. Integration role: used for function-local statics or globals that must avoid static destruction order issues and heap allocation. Risk/study: leaking destruction is intentional, so this is only appropriate for process-lifetime objects.

## `sources/perfetto/include/perfetto/ext/base/paged_memory.h`
Purpose: RAII wrapper for page-aligned virtual memory allocation/commit management. Important symbols/config: `PagedMemory::Allocate`, `AdviseDontNeed`, `EnsureCommitted`, `AllocationFlags` (`kMayFail`, `kDontCommit`), and build-time `TRACK_COMMITTED_SIZE()` toggling commit accounting on Windows/ASAN. Dependencies/integration: tied to OS page semantics and container annotations. Risks/study: `EnsureCommitted` is a no-op on some builds, size tracks requested bytes not full reservation size, and callers must respect commit-vs-reserve behavior.

## `sources/perfetto/include/perfetto/ext/base/periodic_task.h`
Purpose: helper for recurring or one-shot scheduled tasks on a `TaskRunner`. Important symbols: `PeriodicTask`, `Args`, `Start`, `Reset`, optional suspend-aware timerfd mode, `generation_` cancellation token, and `WeakPtrFactory` for safe reposting. Dependencies/integration: uses `ScopedPlatformHandle`, `ThreadChecker`, and task-runner-delayed scheduling. Risks/study: lifetime/cancellation correctness is the main concern; one-shot mode and suspend-aware behavior are platform-dependent.

## `sources/perfetto/include/perfetto/ext/base/pipe.h`
Purpose: simple RAII holder for a pipe’s read/write ends. Important symbols: `Pipe::Create`, `Flags` for blocking/nonblocking creation, and `ScopedPlatformHandle rd/wr`. Integration role: used by subprocess and other IPC helpers. Risk/study: available flag variants differ by platform; actual semantics come from implementation not shown here.

## `sources/perfetto/include/perfetto/ext/base/platform.h`
Purpose: declares hooks around potentially blocking syscalls. Important symbols: `platform::BeforeMaybeBlockingSyscall()` and `AfterMaybeBlockingSyscall()`. Integration role: default builds likely no-op or simple, while internal builds can override for userspace scheduling integration. Study note: this is an extension seam rather than a general utility.

## `sources/perfetto/include/perfetto/ext/base/regex.h`
Purpose: move-only regex abstraction with hidden implementation and a copyable wrapper. Important symbols: `Regex`, `Regex::Create`, `CreateOrCheck`, full/partial match APIs with optional capture groups, `PartialMatchIterator`, `CaseSensitivity`, and `CopyableRegex`. Dependencies/integration: uses `StatusOr`, `std::string_view`, and a pimpl `RegexImpl` implemented elsewhere. Risks/study: match group views borrow from input text, copyability is intentionally expensive because copies recompile the pattern, and `CreateOrCheck` is for trusted constant patterns only.

## `sources/perfetto/include/perfetto/ext/base/rt_mutex.h`
Purpose: chooses a priority-inheritance mutex implementation suitable for real-time threads. Important symbols/config: build-time mode selection macros, `internal::RtFutex`, `internal::RtPosixMutex`, and public alias `MaybeRtMutex`. Dependencies/integration: selection depends on OS and build flags; Android can use PI futexes, Linux/Apple can use `pthread` priority inheritance, otherwise it falls back to `std::mutex`. Risks/study: behavior and performance differ sharply by platform; RT futex path is low-level and TSAN-annotated, so this header is important when analyzing contention or RT latency.

## `sources/perfetto/include/perfetto/ext/base/scoped_file.h`
Purpose: generic RAII resource wrapper plus common file/handle aliases. Important symbols: `ScopedResource<T,...>`, `ScopedFile`, `ScopedFstream`, `ScopedPlatformHandle`, and on non-Windows `ScopedDir`; validity checking is customizable. Dependencies/integration: underpins much of the base layer’s OS resource management. Risks/study: `CheckClose` can turn close failures into `PERFETTO_CHECK`, and pointer invalid-value mismatches are explicitly warned against.

## `sources/perfetto/include/perfetto/ext/base/scoped_mmap.h`
Purpose: RAII wrapper for memory-mapped file regions plus file ownership. Important symbols/config: `PERFETTO_HAS_MMAP()`, `ScopedMmap::FromHandle`, `reset`, `ReadMmapFilePart`, `ReadMmapWholeFile`, and platform-specific `InheritMmappedRange`. Dependencies/integration: combines mapping lifetime with `ScopedPlatformHandle`; Windows additionally tracks a mapping handle. Risks/study: validity is separate from file existence, and only the declared supported OSes expose mmap functionality.

## `sources/perfetto/include/perfetto/ext/base/scoped_sched_boost.h`
Purpose: RAII scheduler-priority boost for the current thread. Important symbols: `SchedPolicyAndPrio`, `SchedOsHooks`, and `ScopedSchedBoost::Boost`; policies model CFS-like `kSchedOther` and RT `kSchedFifo`. Dependencies/integration: returns `StatusOr`, uses `ThreadChecker`, and exposes hook injection for tests. Risks/study: support is Linux/Android-oriented; destructor must restore previous scheduling state, and using wrong priority ranges would be an integration hazard.

## `sources/perfetto/include/perfetto/ext/base/small_set.h`
Purpose: tiny fixed-capacity set optimized for very small cardinalities. Important symbols: `SmallSet<DataType, Size>` with `Add`, `Contains`, iteration, and `static_assert(Size < 16)`. Integration role: avoids heap allocation and hashing for tiny membership sets. Risk/study: lookup is linear and insertion fails once capacity is reached, so callers must handle false from `Add`.

## `sources/perfetto/include/perfetto/ext/base/small_vector.h`
Purpose: vector-like container with inline storage then heap growth. Important symbols: `SmallVector<T, kSize>`, move/copy constructors, `emplace_back`, `pop_back`, `clear`, and internal `Grow()` using aligned allocation. Dependencies/integration: uses Perfetto alloc helpers and manual object lifetime management. Risks/study: non-trivial container code means move/destruction semantics matter; growth destroys old elements after moving, and there is no shrink-to-inline path after heap allocation.

## `sources/perfetto/include/perfetto/ext/base/status_macros.h`
Purpose: convenience macros for propagating `Status` / `StatusOr` failures. Important symbols: `RETURN_IF_ERROR` and `ASSIGN_OR_RETURN`. Integration role: intended for terse error plumbing in functions returning `base::Status`. Risks/study: macros use `__LINE__`-based temporaries and move the value out of `StatusOr`; they are simple but rely on expression return types matching expectations.

## `sources/perfetto/include/perfetto/ext/base/status_or.h`
Purpose: lightweight `StatusOr<T>` similar to Abseil’s type. Important symbols: implicit constructors from `Status` and `T`, `ok()`, `status()`, `value()`, pointer/deref operators, and deduction guide. Dependencies/integration: stores `base::Status` plus `std::optional<T>`. Risks/study: passing `OkStatus()` directly is a fatal misuse, and value access assumes success with only DCHECK protection.

## `sources/perfetto/include/perfetto/ext/base/string_splitter.h`
Purpose: destructive zero-copy tokenizer for mutable strings/C buffers. Important symbols: `StringSplitter`, `EmptyTokenMode`, `Next`, `NextToken`, `cur_token`, `remainder`, and constructors for owned string, raw buffer, or nested splitting. Integration role: offers `strtok`-like behavior without heap allocation. Risks/study: it mutates input by inserting terminators, so token lifetimes and buffer ownership are critical.

## `sources/perfetto/include/perfetto/ext/base/string_utils.h`
Purpose: broad string utility surface covering case conversion, parsing, formatting, trimming, hex encoding, splitting, and stack strings. Important symbols: `CStringTo*` and `StringViewTo*` parsers, `StartsWith`/`EndsWith`/`Contains`, `TrimWhitespace`, `ToHex`, `ReplaceAll`, `SprintfTrunc`, `FindLineWithOffset`, and `StackString<N>`. Dependencies/integration: mixes C and C++ parsing APIs and leans on `StringView`. Risks/study: conversion helpers intentionally mimic some `strtol` quirks, `SprintfTrunc` changes standard snprintf semantics, and `CheckAsciiAndRemoveInvalidUTF8` has validation side effects.

## `sources/perfetto/include/perfetto/ext/base/string_view.h`
Purpose: Perfetto’s non-owning string slice type. Important symbols: `StringView`, `kHashable`, substring/find/comparison helpers, case-insensitive comparisons, `Hash()`, ordering operators, and a `std::hash` specialization. Dependencies/integration: hashes via `FnvHasher` and supports implicit conversion from certain Perfetto-compatible types with `kConvertibleToStringView`. Risks/study: it is not null-terminated, borrowed lifetime is entirely external, and Windows/non-Windows case-insensitive paths differ.

## `sources/perfetto/include/perfetto/ext/base/string_view_splitter.h`
Purpose: non-destructive tokenizer over `StringView`. Important symbols: `StringViewSplitter`, `EmptyTokenMode`, `Next`, `NextToken`, `cur_token`, and `remainder`. Integration role: complements `StringSplitter` when input must remain immutable. Risk/study: returned views borrow the original buffer, and delimiter `'\0'` is specially supported.

## `sources/perfetto/include/perfetto/ext/base/subprocess.h`
Purpose: high-level subprocess management for exec/fork-style launching, stdio piping, output capture, waiting, and killing. Important symbols: `Subprocess`, `Args`, `ResourceUsage`, `Start`, `Wait`, `Call`, `Kill`, `KillAndWaitForTermination`, plus platform-specific state in `MovableState`. Dependencies/integration: built atop `Pipe`, `EventFd`, `ScopedPlatformHandle`, and OS process primitives; also supports a test-only post-fork entrypoint. Risks/study: semantics are intentionally strict around zombies, signal handling, FD preservation, and destructive cleanup; the test-only fork callback is especially subtle in multithreaded code.

## `sources/perfetto/include/perfetto/ext/base/sys_types.h`
Purpose: portability header for common Unix-style types and constants missing on Windows. Important symbols/config: Windows typedef shims for `uid_t`, `gid_t`, `pid_t`, `ssize_t`; Android AID constants; `MachineID`, `kDefaultMachineID`, `kInvalidUid`, and `kInvalidPid`. Integration role: normalizes type availability across the codebase. Study note: it is foundational for IPC and socket credential APIs.

## `sources/perfetto/include/perfetto/ext/base/temp_file.h`
Purpose: RAII helpers for temporary files and directories. Important symbols: `GetSysTempDir`, `TempFile::{Create, CreateUnlinked, Unlink, ReleaseFD}`, and `TempDir::Create`. Dependencies/integration: uses `ScopedFile` and filesystem-side cleanup in destructors. Risks/study: `CreateUnlinked` changes filesystem visibility semantics while retaining the FD, and move-only ownership prevents accidental double cleanup.

## `sources/perfetto/include/perfetto/ext/base/thread_annotations.h`
Purpose: exposes TSAN benign-race annotation macro when supported. Important symbols: `PERFETTO_ANNOTATE_BENIGN_RACE_SIZED`. Integration role: lets low-level concurrent structures document intentional races in sanitizer builds. Study note: Windows TSAN is explicitly excluded, so annotations disappear there.

## `sources/perfetto/include/perfetto/ext/base/thread_checker.h`
Purpose: runtime thread-affinity checker enabled mainly in DCHECK builds. Important symbols: `ThreadChecker`, `CalledOnValidThread`, `DetachFromThread`, and macros `PERFETTO_THREAD_CHECKER`, `PERFETTO_DCHECK_THREAD`, `PERFETTO_DETACH_FROM_THREAD`. Dependencies/integration: used widely in weak pointers, timers, and task-runner-owned objects. Risks/study: in release or Chromium builds the macros can compile away, so it is a debugging aid rather than a correctness mechanism.

## `sources/perfetto/include/perfetto/ext/base/thread_task_runner.h`
Purpose: owns a dedicated thread running a `MaybeLockFreeTaskRunner`. Important symbols: `ThreadTaskRunner::CreateAndStart`, `PostTaskAndWaitForTesting`, `GetThreadCPUTimeNsForTesting`, `GetThreadIdForTesting`, and `get()`. Dependencies/integration: proxies the `TaskRunner` interface while ensuring runner construction/destruction happen on the task thread. Risks/study: callers must not call `Quit()` on the exposed underlying runner pointer; shutdown ownership is centralized in this wrapper.

## `sources/perfetto/include/perfetto/ext/base/thread_utils.h`
Purpose: thread naming helpers with platform-specific implementations. Important symbols: `MaybeSetThreadName` and `GetThreadName`. Dependencies/integration: uses `pthread_*name*` on POSIX-family systems, `prctl` on Android, and exported implementations on Windows. Risks/study: thread names are truncated to 15 characters on supported POSIX systems due to platform limits.

## `sources/perfetto/include/perfetto/ext/base/threading/BUILD.gn`
Purpose: GN target for the threading extension headers. Important configuration: source set `threading` exports `thread_pool.h` and depends on `..:base` plus GN `default_deps`. Integration role: separates the bounded CPU thread pool into its own small public target. Study note: this target is header-only at the include surface shown here.

## `sources/perfetto/include/perfetto/ext/base/threading/thread_pool.h`
Purpose: fixed-size FIFO thread pool for CPU-bound work. Important symbols: `ThreadPool`, constructor with thread count, `PostTask`, `RunThreadLoop`, internal `pending_tasks_`, `thread_waiter_`, and `quit_`. Dependencies/integration: uses mutex/condition variable plus thread annotations. Risks/study: comments explicitly say it is unsuitable for long-blocking IO tasks because blocked workers can starve the queue.

## `sources/perfetto/include/perfetto/ext/base/unix_socket.h`
Purpose: cross-platform socket abstraction ranging from raw send/recv wrappers to event-driven nonblocking connection management. Important symbols: `SockType`, `SockFamily`, `SockPeerCredMode`, `UnixSocketRaw`, `UnixSocket`, `EventListener`, `GetSockFamily`, `GetNetAddrInfo`, `SockShmemSupported`, and `WatchUnixSocketCreation`. Dependencies/integration: central to IPC, HTTP server, and task-runner FD watch integration; peer UID/PID support is platform-specific. Risks/study: state machine semantics are strict, send/receive may transfer FDs on POSIX, and address-family parsing plus Windows/Unix divergence make this one of the more important transport headers.

## `sources/perfetto/include/perfetto/ext/base/unix_task_runner.h`
Purpose: current-thread task runner with immediate tasks, delayed tasks, and FD watch integration. Important symbols: `UnixTaskRunner`, `Run`, `Quit`, `PostTask`, `PostDelayedTask`, `AddFileDescriptorWatch`, `AdvanceTimeForTesting`, `QuitCalled`, and `MaybeRtMutex`-protected queues/maps. Dependencies/integration: uses `EventFd`, `thread_utils`, `thread_checker`, and platform-specific `poll`/wait handles. Risks/study: task/thread affinity assumptions are documented, and this is the non-lock-free scheduler implementation behind `MaybeLockFreeTaskRunner` fallback.

## `sources/perfetto/include/perfetto/ext/base/utils.h`
Purpose: mixed low-level utility header for page size caching, alignment, environment, allocator hooks, daemonization, executable path discovery, aligned allocation, scope-exit, and hex dumping. Important symbols: `PERFETTO_EINTR`, `GetSysPageSize`, `AlignUp`, `SetEnv`, `UnsetEnv`, `MaybeReleaseAllocatorMemToOS`, `GetCurrentUserId`, `Daemonize`, `AlignedAlloc`/`AlignedFree`, `AlignedUniquePtr`, `OnScopeExit`, and `HexDump`. Integration role: shared substrate for many other base headers. Risks/study: some helpers are OS-policy-heavy (`Daemonize`, env mutation), and `AssumeLittleEndian` hard-fails big-endian builds.

## `sources/perfetto/include/perfetto/ext/base/uuid.h`
Purpose: UUID value type plus generator declaration. Important symbols: `Uuid`, constructors from string or two `int64_t` halves, `msb`/`lsb` accessors and setters, `ToString`, `ToPrettyString`, and `Uuidv4()`. Dependencies/integration: stores raw 16-byte array and exports symbols. Risks/study: half ordering is fixed by this representation, so serialization/interoperability should follow these methods rather than raw assumptions.

## `sources/perfetto/include/perfetto/ext/base/variant.h`
Purpose: convenience helpers around `std::variant` for compile-time type index lookup and DCHECK-backed fast access. Important symbols: `variant_index<VariantType, T>()` and `unchecked_get<T>(variant)`. Integration role: improves ergonomics when variant alternatives are unique and callers already know the active type. Risks/study: `unchecked_get` is only checked in DCHECK builds; wrong-type access is UB in release.

## `sources/perfetto/include/perfetto/ext/base/version.h`
Purpose: exposes build/version identity strings. Important symbols: `GetVersionString()` and `GetVersionCode()`. Integration role: lets tools compare build provenance without parsing detailed metadata. Study note: comments explicitly say the string formats are approximate and unstable for parsing.

## `sources/perfetto/include/perfetto/ext/base/waitable_event.h`
Purpose: simple cross-thread notification primitive backed by condition variable. Important symbols: `WaitableEvent::Wait` and `Notify`, with internal `notifications_` count. Dependencies/integration: lightweight synchronization utility for tests or orchestration code. Risks/study: semantics are counting notifications rather than reset/manual-reset style named events.

## `sources/perfetto/include/perfetto/ext/base/watchdog.h`
Purpose: platform-selecting public watchdog API plus shared crash-reason metadata. Important symbols/config: `WatchdogCrashReason`, `WatchdogCrashInfo`, default CPU/memory limits, and `RunTaskWithWatchdogGuard`. Dependencies/integration: includes either `watchdog_posix.h` or `watchdog_noop.h` depending on `PERFETTO_WATCHDOG`. Study note: this header is the policy-facing layer; actual enforcement behavior is in the platform-specific implementation.

## `sources/perfetto/include/perfetto/ext/base/watchdog_noop.h`
Purpose: stub watchdog implementation for unsupported/non-watchdog builds. Important symbols: `Watchdog`, nested `Timer`, and no-op `Start`, `SetMemoryLimit`, `SetCpuLimit`, `CreateFatalTimer`. Integration role: preserves API shape without enforcement. Risk/study: code using the watchdog API may silently become non-protective on these builds.

## `sources/perfetto/include/perfetto/ext/base/watchdog_posix.h`
Purpose: real watchdog implementation for POSIX-supported builds, enforcing fatal timers and CPU/RSS guardrails. Important symbols: `ProcStat`, `ReadProcStat`, `Watchdog::TimerData`, `Watchdog::Timer`, `WindowedInterval`, `Start`, `SetMemoryLimit`, `SetCpuLimit`, and watchdog thread/timerfd machinery. Dependencies/integration: uses `TaskRunner` for optional fatal-handler posting, `ScopedPlatformHandle`, monotonic/boot/cpu clocks, and internal sampling windows. Risks/study: this code is policy-critical; window sizing must match polling interval, timers are process-crashing guardrails, and handler grace-period behavior affects failure reporting.

## `sources/perfetto/include/perfetto/ext/base/weak_ptr.h`
Purpose: simple single-threaded weak pointer facility. Important symbols: `WeakPtr<T>` and `WeakPtrFactory<T>` with shared `T*` handle invalidated in the factory destructor. Dependencies/integration: enforced by `ThreadChecker`; widely used to drop delayed/task-runner callbacks after object destruction. Risks/study: pointer acquisition can be done cross-thread, but dereference is only safe on the factory’s bound thread.

## `sources/perfetto/include/perfetto/ext/base/weak_runner.h`
Purpose: task-posting helper that invalidates posted closures when the owner is destroyed. Important symbols: `WeakRunner`, `PostTask`, `PostDelayedTask`, `task_runner()`, and internal shared `destroyed_` flag. Integration role: lighter-weight alternative to hand-rolling weak-post wrappers for self-owned async tasks. Risks/study: destruction only guards execution, not concurrent calls to `PostTask` itself; caller must keep the `WeakRunner` alive while posting.

## `sources/perfetto/include/perfetto/ext/ipc/BUILD.gn`
Purpose: GN target for the public IPC header surface. Important configuration: source set `ipc` publicly depends on `protozero` and `../base`, and exports client/host/service/codegen-related headers. Integration role: packages Perfetto’s typed IPC layer as a separate extension module. Study note: the listed headers show both runtime primitives and codegen support are part of the public surface.

## `sources/perfetto/include/perfetto/ext/ipc/async_result.h`
Purpose: result wrapper for asynchronous IPC replies. Important symbols: `AsyncResult<T>`, `Create()`, `success()`, `has_more()`, `fd()`, and ownership of an optional protobuf message plus optional transferred FD. Dependencies/integration: constrained to `ProtoMessage` subclasses and used by `Deferred<T>` callbacks. Risks/study: success is encoded by presence of `msg_`, and streaming replies use `has_more`, so callback code must handle partial/multi-message lifecycles.

## `sources/perfetto/include/perfetto/ext/ipc/basic_types.h`
Purpose: foundational IPC type aliases and constants. Important symbols/config: `ProtoMessage`, `ServiceID`, `MethodID`, `ClientID`, `RequestID`, `kUseTCPSocket`, `kIPCBufferSize`, and IPC-local `kInvalidUid`. Dependencies/integration: bridges IPC code with `protozero::CppMessageObj` and platform build flags. Study note: `kIPCBufferSize = 128 KiB` is an important transport contract because oversized messages auto-disconnect.

## `sources/perfetto/include/perfetto/ext/ipc/client.h`
Purpose: abstract client-side IPC multiplexer for generated service proxies. Important symbols: `Client`, nested `ConnArgs`, `CreateInstance`, `BindService`, `UnbindService`, and `TakeReceivedFD`. Dependencies/integration: depends on `UnixSocket`, `TaskRunner`, `WeakPtr<ServiceProxy>`, and supports either named-socket connect/retry or adopting an already-connected socket. Risks/study: received FD handling is single-slot and move-based, so callers must drain it promptly.

## `sources/perfetto/include/perfetto/ext/ipc/client_info.h`
Purpose: immutable identity record for remote IPC clients. Important symbols: `ClientInfo` fields/accessors for `client_id`, `uid`, `pid`, `machine_id`, and `machine_name`, plus comparison operators. Integration role: passed into services to identify the currently serviced remote endpoint. Risks/study: comments indicate some fields mirror trace packet identity fields and must stay in sync with other schema consumers.

## `sources/perfetto/include/perfetto/ext/ipc/codegen_helpers.h`
Purpose: helper templates used only by autogenerated IPC `.cc` files. Important symbols: `_IPC_Decoder<T>` for parsing protobuf payloads and `_IPC_Invoker<TSvc, TReq, TReply, Method>` for dispatching typed service methods through generic `Service`/`ProtoMessage` interfaces. Dependencies/integration: ties generated code to `Deferred` and `Service` abstractions. Study note: this file is the narrow bridge between codegen and runtime dispatch.

## `sources/perfetto/include/perfetto/ext/ipc/deferred.h`
Purpose: async callback wrapper shared between client and host reply paths. Important symbols: `DeferredBase` and typed `Deferred<T>` with `Bind`, `Resolve`, `Reject`, move semantics, and automatic rejection on destruction if unresolved. Dependencies/integration: adapts typed `AsyncResult<T>` to generic `AsyncResult<ProtoMessage>` storage. Risks/study: destructor-based rejection is deliberate to avoid silently lost callbacks; move semantics are central to ownership transfer across generated glue.

## `sources/perfetto/include/perfetto/ext/ipc/host.h`
Purpose: abstract host-side IPC registry and dispatcher. Important symbols: `Host::CreateInstance` overloads, `CreateInstance_Fuchsia`, `ExposeService`, `AdoptConnectedSocket_Fuchsia`, and `SetSocketSendTimeoutMs`. Dependencies/integration: builds atop `UnixSocket`, `TaskRunner`, and `Service` implementations. Risks/study: socket mode differs across platforms, and Fuchsia’s adopt/send-fd callback path is a distinct integration mode.

## `sources/perfetto/include/perfetto/ext/ipc/service.h`
Purpose: base class for autogenerated host-side service implementations. Important symbols: `GetDescriptor`, `OnClientDisconnected`, `client_info()`, `TakeReceivedFD()`, and `use_shmem_emulation()`. Dependencies/integration: `HostImpl` populates `client_info_`, manages outstanding received FD ownership, and sets shared-memory emulation mode. Risks/study: received FD ownership is intentionally indirect and per-client serialized; only one outstanding FD-bearing invocation per client is supported.

## `sources/perfetto/include/perfetto/ext/ipc/service_descriptor.h`
Purpose: pure metadata structure describing IPC services and methods for runtime dispatch. Important symbols: `ServiceDescriptor`, nested `Method`, `DecoderFunc`, `InvokerFunc`, `service_name`, and `methods`. Dependencies/integration: consumed by both client and host sides to map names, decode protobuf payloads, and invoke typed implementations. Risks/study: method order is explicitly not stable across versions, so peers must translate by name rather than assuming matching numeric positions.
