## `sources/perfetto/src/profiling/memory/bookkeeping.h`
- Purpose: declares `HeapTracker`, the per-process allocation bookkeeping core used after unwinding. It tracks live allocations by address plus aggregate per-callstack accounting, sharing callstack nodes through `GlobalCallstackTrie`.
- Important symbols: `CallstackAllocations` stores a trie node plus either `retain_max` state (`max/cur/max_count/cur_count`) or cumulative totals (`allocated/freed/allocation_count/free_count`) via a tagged-by-mode union; `Allocation` increments/decrements `CallstackAllocations::allocs` on ownership changes; `pending_operations_` encodes out-of-order malloc/free sequencing.
- Dependencies: `GlobalCallstackTrie`, `Interned<Frame>` cache, `unwindstack::FrameData`, and `unwound_messages.h` types. The frame cache is keyed by absolute PC and explicitly invalidated when maps may have changed.
- Integration role: producer-side unwinding feeds `RecordMalloc`/`RecordFree`; dump code consumes `GetCallstackAllocations` and `GetAllocations`. `dump_at_max_mode_` switches semantics between cumulative traffic and “retained at peak” reporting.
- Risks: heavy reliance on manual lifecycle/refcount conventions; `CallstackAllocations` cleanup is intentionally delayed until a later dump, so zero-live callstacks can persist transiently; correctness depends on monotonic sequence-number handling across out-of-order arrivals; the union requires mode-consistent access.
- Study notes: `GetCallstackAllocations` does a two-phase GC of dead callstacks so dumps can still emit alloc/free deltas for recently emptied sites. `AddToCallstackAllocations` has an O(n) reset path when a new global max is found but not via adjacent sequence numbers.

## `sources/perfetto/src/profiling/memory/bookkeeping_dump.cc`
- Purpose: implements `DumpState` helpers that serialize heap samples, interned maps/frames/strings, and callstacks into `TraceWriter` packets.
- Important symbols/config: `kPacketSizeThreshold = 400000` keeps packets under a conservative pre-submessage limit for 500 KB chunk constraints; `WriteAllocation` writes either `self_max`/`self_max_count` or total alloc/free fields.
- Dependencies: `InterningOutputTracker`, `ProfilePacket`/`InternedData` pbzero APIs, `HeapTracker::CallstackAllocations`, `GlobalCallstackTrie`.
- Integration role: used by `HeapprofdProducer::DumpProcessState` to convert `HeapTracker` state into trace packets while preserving interning continuity across packet boundaries.
- Risks: packet continuation semantics are stateful and subtle; `DumpCallstacks` intentionally emits an extra packet boundary to terminate a continued sequence, so misuse could confuse consumers.
- Study notes: callstacks are only queued for dumping when `intern_state_->IsCallstackNew(...)` reports they were not previously interned for this incremental stream.

## `sources/perfetto/src/profiling/memory/bookkeeping_dump.h`
- Purpose: declares `DumpState`, a short-lived dumping helper that owns current trace/profile packet state while serializing one process’s heap samples.
- Important symbols: `MakeTracePacket`, `MakeProfilePacket`, `GetCurrentProcessHeapSamples`, `GetCurrentInternedData`; `current_process_fill_header_` is a callback that fills per-process metadata onto each `ProcessHeapSamples`.
- Dependencies: `TraceWriter`, `InterningOutputTracker`, `bookkeeping.h`, pbzero profiling/interning proto headers.
- Integration role: separates packet-chunking/interning mechanics from the producer’s higher-level dump traversal.
- Risks: object is explicitly stack-only/temporary; internal raw pointers (`current_profile_packet_`, `current_interned_data_`, `current_process_heap_samples_`) are only valid until the next packet rollover.
- Study notes: `MakeProfilePacket()` increments the shared heapprofd stream index via `HeapprofdNextIndexMutable()`, so packet ordering is externally coordinated through `InterningOutputTracker`.

## `sources/perfetto/src/profiling/memory/bookkeeping_unittest.cc`
- Purpose: exercises `HeapTracker` behavior for replacement, free ordering, max-retained mode, multiple trackers sharing a global trie, and arbitrary operation permutations.
- Important cases: `Replace` and `ReplaceAlloc` validate address reuse; `OutOfOrder` and `ArbitraryOrder` stress sequence-number logic; `Max`/`Max2` verify dump-at-max semantics and timestamps.
- Dependencies: only visible dependency is `GlobalCallstackTrie` plus synthetic `unwindstack::FrameData` stacks and GoogleTest/Mock.
- Integration role: this is the primary executable spec for bookkeeping semantics since implementation bodies are not shown in this prompt.
- Risks surfaced by tests: empty stacks must not crash; old callstack allocations need two dump passes to GC; active size should remain stable under delayed/out-of-order frees.
- Study notes: `ArbitraryOrder` is especially useful because it asserts final state is permutation-stable even when dump calls interleave with alloc/free operations.

## `sources/perfetto/src/profiling/memory/client.cc`
- Purpose: implements the in-process heapprofd client that handshakes with the daemon, captures stack/register context on sampled allocations, and writes malloc/free records into shared memory.
- Important symbols/config: `GetMaxTries` derives retry count from `block_client` and `block_client_timeout_us`; `CreateAndHandshake` transfers `/proc/self/maps` and `/proc/self/mem` FDs, receives `ClientConfiguration` plus shared-memory FD, then switches the control socket to nonblocking; `RecordMalloc` packages `AllocMetadata` and stack payload; `RecordFree` writes `FreeEntry`.
- Dependencies: Linux syscalls (`prctl`, `sigaltstack`, `clock_gettime`, `/proc/self/maps` parsing), `unwindstack` register capture, `SharedRingBuffer`, `wire_protocol.h`, `UnixSocketRaw`, `base::GetThreadId`.
- Integration role: this is the hot-path library component used by malloc hooks or custom heaps. It is the sole producer of wire-format records consumed by unwinding workers and later `HeapTracker`.
- Risks: code runs under malloc/free interception constraints and avoids heap use; stack-bound discovery is architecture- and libc-sensitive; post-fork/vfork detection is heuristic for `clone`/`vfork`; ring-buffer backpressure can force disconnect/error state.
- Study notes: main-thread stack bounds are cached from `/proc/self/maps` because `pthread_getattr_np` can allocate on bionic main thread; RISC-V gets special stack-pointer extraction logic because frame-pointer semantics are unreliable.

## `sources/perfetto/src/profiling/memory/client.h`
- Purpose: declares the thread-safe client API used by hooks to report sampled malloc/free activity to heapprofd.
- Important symbols: `StackRange`; `Client::CreateAndHandshake`, `ConnectToHeapprofd`, `RecordMalloc`, `RecordFree`, `RecordHeapInfo`; `sequence_number_` is per-heap and sized from `ClientConfiguration{}.heaps`.
- Dependencies: `UnixSocketRaw`, `SharedRingBuffer`, `Sampler` config types, `UnhookedAllocator`, `wire_protocol.h`, optional RISC-V `unwindstack::ArchEnum`.
- Integration role: the header documents a key invariant: this class should avoid heap allocations because destruction may re-enter hooked `free`.
- Risks: public constructor exists only for `allocate_shared`; misuse outside `CreateAndHandshake` bypasses handshake invariants. `IsConnected` is a control-socket probe, not a full session-health guarantee.
- Study notes: the exposed adaptive-sampling getters are used by `client_api.cc` to dynamically increase sampling intervals when shared memory becomes pressured.

## `sources/perfetto/src/profiling/memory/client_api.cc`
- Purpose: implements the public C heap profiling API (`perfetto/heap_profile.h`) and global session/heap state around a shared `Client`.
- Important symbols: internal `AHeapInfo` stores callbacks, `Sampler`, readiness/enabled flags, and adaptive-sampling thresholds; `g_client_arr` uses placement-new to avoid static init ordering issues; `g_client_lock` is a custom spinlock protecting the shared client and sampler decisions.
- Dependencies: public API header plus internal `Client`, `Sampler`, `ScopedSpinlock`, `UnhookedAllocator`, `ConstructClient` factory hook, `GetHeapSamplingInterval` from wire-protocol-facing config helpers.
- Integration role: bridges application-facing heap registration/reporting into the lower-level `Client`. It also manages lifecycle across session init, shutdown, heap enable/disable callbacks, and atfork cleanup.
- Risks: callbacks intentionally run unlocked to avoid deadlocks, which creates state-transition subtlety; global arrays cap heap count at 256; fork handling is deliberately leaky in the child to stay safe under hostile multithreaded forks.
- Study notes: `AHeapProfile_reportAllocation` performs sampling under lock, copies out a shared_ptr, unlocks, then records the sample. Adaptive sampling doubles the interval and emits `RecordHeapInfo` updates when shared-memory availability drops below threshold.

## `sources/perfetto/src/profiling/memory/client_api_benchmark.cc`
- Purpose: microbenchmarks the public heap profiling API under several sampling regimes and enabled/disabled heap states.
- Important symbols/config: custom benchmark-local `ConstructClient` returns a synthetic `Client` backed by a local socketpair and infinite-capacity test ring buffer; `GetHeapId()` lazily registers a single benchmark heap.
- Dependencies: Google Benchmark, public heap profile API, `Client`, `SharedRingBuffer`, and the factory hook mechanism from `client_api_factory.h`.
- Integration role: provides performance baselines for API overhead independent of the full daemon/unwinder stack.
- Risks: benchmark global state (`g_client_config`, `g_shmem_fd`, static heap id) is reused across benchmark functions; it is suited to single-process benchmark execution, not isolation-heavy scenarios.
- Study notes: the benchmark distinguishes sampled allocations (`3200` at interval `32000`), rarely sampled allocations (`1` at huge interval), explicit samples, and disabled-heap fast paths.

## `sources/perfetto/src/profiling/memory/client_api_factory.h`
- Purpose: declares the platform/environment-specific factory seam used by `client_api.cc` to bootstrap a `Client`.
- Important symbols: `StartHeapprofdIfStatic()` and `ConstructClient(UnhookedAllocator<Client>)`.
- Dependencies: only `UnhookedAllocator` and forward declaration of `Client`.
- Integration role: allows the same public API layer to work against Android central daemon mode, standalone forked mode, benchmarks, and tests by linking a different factory implementation.
- Risks: this is a link-time contract; missing or wrong implementation changes runtime behavior without any compile-time type mismatch beyond signature.
- Study notes: the design keeps `client_api.cc` agnostic to daemon topology.

## `sources/perfetto/src/profiling/memory/client_api_factory_android.cc`
- Purpose: Android factory implementation that connects the client API to the central heapprofd daemon socket.
- Important symbols/config: `ConstructClient` calls `Client::ConnectToHeapprofd(kHeapprofdSocketFile)` then `CreateAndHandshake`; `StartHeapprofdIfStatic` is a no-op here.
- Dependencies: Android build flag enforcement, `UnixSocketRaw`, `Client`, `kHeapprofdSocketFile` from wire protocol/internal config.
- Integration role: this is the normal production path for Android central-daemon profiling.
- Risks: any failure to connect or handshake just returns `nullptr`, causing API init to fail quietly at higher layers except for logging.
- Study notes: compile-time `#error` ensures this file is not used off Android.

## `sources/perfetto/src/profiling/memory/client_api_factory_standalone.cc`
- Purpose: standalone/non-central factory that forks a private heapprofd child process and communicates with it over inherited socketpairs.
- Important symbols: `StartHeapprofdIfStatic` forks, daemonizes the child, starts `HeapprofdProducer` in `HeapprofdMode::kChild`, and installs a detached monitor thread in the parent; `ConstructClient` creates a per-session socketpair and sends the server end to the child over `g_client_sock`.
- Dependencies: `HeapprofdProducer`, `GetProducerSocket`, `UnixSocketRaw`, `MaybeLockFreeTaskRunner`, `Watchdog`, `GetCmdlineForPID`, environment variable `PERFETTO_HEAPPROFD_BLOCKING_INIT`.
- Integration role: supports environments where the profiled process runs its own private heapprofd rather than talking to the system daemon directly.
- Risks: daemonization plus manual FD cleanup are error-prone; detached monitor thread means lifecycle is intentionally loose; parent waits for the initial fork child before starting monitor flow.
- Study notes: the child’s `SetDataSourceCallback` sends a byte back to the parent so `MonitorFd` can trigger `AHeapProfile_initSession` for newly started sessions.

## `sources/perfetto/src/profiling/memory/client_api_noop.cc`
- Purpose: provides a stubbed-out implementation of the public heap profiling API that always disables profiling.
- Important symbols: all exported `AHeapProfile_*` functions return null/zero/false or no-op.
- Dependencies: only the public/internal API declarations.
- Integration role: link target for builds where heapprofd support is intentionally absent but ABI compatibility is still required.
- Risks: silent no-op behavior can mask misconfiguration if callers assume profiling is active.
- Study notes: useful as the baseline ABI surface; behavior is intentionally minimal and deterministic.

## `sources/perfetto/src/profiling/memory/client_api_unittest.cc`
- Purpose: tests the public C API against a fake locally constructed `Client`.
- Important cases: `NoClient` verifies reporting is false before session init; `ClientEnabledHeap` and `ClientAllHeaps` verify allocations reach shared memory when config matches explicitly or via `all_heaps`.
- Dependencies: same factory override pattern as benchmarks, `SharedRingBuffer`, `UnixSocketRaw`, public API, GoogleTest.
- Integration role: validates the client API layer separately from daemon/service plumbing.
- Risks surfaced: session teardown after server disconnect must flip later reports back to false.
- Study notes: the tests assert activity indirectly by checking `ringbuf->BeginRead()` rather than decoding the payload.

## `sources/perfetto/src/profiling/memory/client_unittest.cc`
- Purpose: unit-tests low-level client helpers for stack range discovery, main-thread assumptions, and retry-count calculation.
- Important cases: `GetThreadStackRangeBase`, `GetSigaltStackRange`, `GetMainThreadStackRange`, `IsMainThread`, and `GetMaxTries*` variants.
- Dependencies: POSIX signal/altstack behavior, threads, `ClientConfiguration`, GoogleTest.
- Integration role: documents environment assumptions that the allocation hot path relies on.
- Risks surfaced: tests explicitly note the implementation assumes downward-growing stacks; sanitizer builds disable the altstack test.
- Study notes: the `IsMainThread` test encodes an important Android/Linux assumption used elsewhere: `getpid() == GetThreadId()` for the main thread.

## `sources/perfetto/src/profiling/memory/heap_profile_internal.h`
- Purpose: internal C header exposing `AHeapProfile_initSession` to standalone launcher or libc integration code.
- Important symbols: only `AHeapProfile_initSession(malloc_fn, free_fn)`, with nullability annotations and `extern "C"`.
- Dependencies: standard C types and GCC diagnostic shims for `_Nullable/_Nonnull`.
- Integration role: separates the public reporting API from the session-start entrypoint, which is not part of the external public header.
- Risks: callers pass allocator function pointers that become part of `UnhookedAllocator` behavior, so wrong pointers affect client lifetime safety.
- Study notes: very small but important ABI boundary between loader/runtime code and the client API implementation.

## `sources/perfetto/src/profiling/memory/heapprofd.cc`
- Purpose: executable entrypoint for the heapprofd daemon, including crash-cleanup mode and central-daemon startup.
- Important symbols/config: `GetListeningSocket()` reads inherited socket FD from `kHeapprofdSocketEnvVar`; `StartCentralHeapprofd()` creates `HeapprofdProducer`, listens for clients, installs `SIGUSR1` handler to trigger `DumpAll()`, and also starts `JavaHprofProducer`.
- Dependencies: `EventFd`, `MaybeLockFreeTaskRunner`, `Watchdog`, `UnixSocket::Listen`, producer classes, tracing default socket, system properties reset helpers.
- Integration role: this file wires the native heap producer into the standalone daemon process model.
- Risks: `SIGUSR1` handler only notifies an `EventFd`, which is safe, but manual dump triggering is operationally subtle; startup assumes the listening socket is inherited from init/environment.
- Study notes: `--cleanup-after-crash` is a distinct mode that only resets heapprofd-related system properties and exits.

## `sources/perfetto/src/profiling/memory/heapprofd.h`
- Purpose: trivial declaration header for `HeapprofdMain`.
- Important symbols: `int HeapprofdMain(int argc, char** argv);`
- Dependencies: none beyond namespace wrapping.
- Integration role: provides the callable entrypoint for whichever binary or launcher embeds heapprofd.
- Risks: none visible in this header.
- Study notes: all substantive daemon behavior lives in `heapprofd.cc`.

## `sources/perfetto/src/profiling/memory/heapprofd_end_to_end_test.cc`
- Purpose: large end-to-end test harness covering central/static modes, malloc/custom allocators, startup discovery, multiple heaps/processes, re-init, vfork handling, sampling accuracy, dump-at-max, and trace decoding.
- Important symbols/config: `MakeTraceConfig`, `ContinuousDump`, helper subprocess launchers driven by environment variables, `TraceProcessorTestHelper`, and many validation helpers (`ValidateHasSamples`, `ValidateSampleSizes`, `ValidateRejectedConcurrent`, etc.).
- Dependencies: tracing service test harness, trace processor SQL (`experimental_flamegraph`), public API, heapprofd config protos, subprocess/pipe utilities, GoogleTest parameterization.
- Integration role: this is the highest-level executable spec for how client API, daemon, producer, dumping, and trace consumption fit together.
- Risks: test logic is timing-sensitive (`sleep`, `usleep`, handshakes via env+pipes); behavior differs by platform/build flags, especially startup interception and vfork tests.
- Study notes: the file embeds mini child programs via env-driven branches instead of shipping separate binaries. Accurate tests verify totals like 40 allocated / 25 freed and 30 retained-at-peak, which are strong anchors for understanding bookkeeping semantics.

## `sources/perfetto/src/profiling/memory/heapprofd_producer.cc`
- Purpose: implements the tracing-service producer responsible for configuring profiling sessions, activating client processes, receiving unwound records, maintaining per-process state, and dumping profiles.
- Important symbols/config: `HeapprofdConfigToClientConfiguration`; `kHeapprofdDataSource`, `kUnwinderThreads = 5`, connection backoff constants, default/max shared-memory sizes, profiling signal `__SIGRTMIN + 4`; `HandleAllocRecord`, `HandleFreeRecord`, `DumpProcessState`, `ShutdownDataSource`, guardrail checks.
- Dependencies: tracing producer APIs, `SharedRingBuffer`, `HeapTracker`, `DumpState`, `UnwindingWorker`, system properties, process discovery helpers, guardrail helpers, pbzero profile protos.
- Integration role: this is the orchestrator between tracing configs and all lower-level pieces. It owns per-data-source `TraceWriter`, per-process `HeapTracker`, and the global `GlobalCallstackTrie`.
- Risks: many async state machines intersect here: tracing-service lifecycle, client socket handshake, unwinder worker callbacks, continuous dump timers, flush completion, and stop timeouts. Concurrent-session rejection is manual and mode-dependent. Shutdown paths intentionally drop stragglers after timeout.
- Study notes: in streaming mode, alloc/free records bypass `HeapTracker` and are written directly as `streaming_allocation`/`streaming_free`. In normal mode, symbol-prefix filtering mutates function names to `"FILTERED"` before bookkeeping. Startup vs signaled attachment is preserved via `from_startup`.

## `sources/perfetto/src/profiling/memory/heapprofd_producer.h`
- Purpose: declares `HeapprofdProducer`, its socket delegate, per-process/per-data-source state, and the config-to-client translation helper.
- Important symbols: `HeapprofdMode { kCentral, kChild }`; nested `ProcessState::HeapInfo` containing `HeapTracker`, heap name, current/original sampling intervals; nested `DataSource` with trace writer, config, client config, rejected/signaled PIDs, interning state, guardrail config, dump scheduling state.
- Dependencies: tracing core interfaces, socket/event-loop types, `bookkeeping.h`, `bookkeeping_dump.h`, `system_property.h`, `unwinding.h`, `unwound_messages.h`.
- Integration role: makes the producer’s ownership graph explicit: endpoint and global callstack trie outlive all data sources; task runner drives reconnects/dumps; unwind workers callback back into the producer.
- Risks: large mutable state surface with raw ordering assumptions. The header notes child mode has special invariants but does not fully encode them in types.
- Study notes: `MaybeFinishDataSource` is the key teardown gate: a data source only dies when shutting down and both `process_states` and `rejected_pids` are empty.

## `sources/perfetto/src/profiling/memory/heapprofd_producer_integrationtest.cc`
- Purpose: integration test that spins up an in-process tracing service and heapprofd producer thread, then verifies the producer can survive tracing-service restart and reconnect.
- Important symbols: `TracingServiceThread`, `HeapprofdThread`, `TraceConsumer`, `StartHeapprofdTrace`, `CreateHeapprofdClient`, `Restart` test.
- Dependencies: IPC tracing service/consumer hosts, thread task runners, tmp socket paths, `Client`, `UnhookedAllocator`, GoogleMock.
- Integration role: specifically tests producer reconnection logic (`OnDisconnect` -> `Restart` -> reconnect/register data source) rather than heap profiling data correctness.
- Risks: restart sequencing depends on async propagation and socket file removal/recreation; the test uses sync points to reduce but not eliminate timing coupling.
- Study notes: this test creates a real connected heapprofd client mainly to ensure the producer has active state when the service disappears.

## `sources/perfetto/src/profiling/memory/heapprofd_producer_unittest.cc`
- Purpose: unit-tests histogram bucketing, data-source registration, and `HeapprofdConfigToClientConfiguration`.
- Important cases: config translation covers default heap insertion, per-heap intervals, overflowed heap names, zero-interval rejection, adaptive sampling settings, `all_heaps`, and excluded heaps encoded with interval `0`.
- Dependencies: `MockProducerEndpoint`, `DataSourceDescriptor`, `ClientConfiguration`, `HeapprofdConfig`, GoogleTest/Mock.
- Integration role: acts as a focused spec for how config protobuf fields become wire-facing client configuration.
- Risks surfaced: too-long heap names are skipped, not fatal; too many heaps are truncated in implementation; zero sampling interval is rejected.
- Study notes: `exclude_heaps` is represented by appending explicit heap entries with interval `0`, relying on downstream lookup semantics to mean “disabled”.

## `sources/perfetto/src/profiling/memory/heapprofd_standalone_client_example.cc`
- Purpose: minimal example program showing how a custom allocator-like source can report allocations to heapprofd using the public API.
- Important symbols: registers heap `"test"` once, repeatedly calls `AHeapProfile_reportAllocation` from `OtherFn`, then sleeps.
- Dependencies: only `perfetto/heap_profile.h` and `unistd.h`.
- Integration role: demonstrates external consumer usage of the API without exposing any internal session/bootstrap details.
- Risks: example never reports frees, so profiles will show continuously retained allocations; it also uses a very generic heap name.
- Study notes: good for understanding the smallest possible reporting loop, but not representative of realistic balanced alloc/free instrumentation.

## `sources/perfetto/src/profiling/memory/include/perfetto/heap_profile.h`
- Purpose: public C API for registering heaps and reporting allocations/frees so heapprofd can attribute them to callstacks.
- Important symbols/config: `HEAPPROFD_HEAP_NAME_SZ = 64`; opaque `AHeapInfo` and callback info structs; `AHeapInfo_create`, callback setters, `AHeapProfile_registerHeap`, `AHeapProfile_reportAllocation`, `AHeapProfile_reportSample`, `AHeapProfile_reportFree`.
- Dependencies: plain C ABI with nullability macros and `extern "C"` support.
- Integration role: this is the stable library-facing surface consumed by custom allocators and instrumentation code; all internals in this group ultimately exist to serve this API.
- Risks: callers must keep allocation IDs unique per live allocation; `reportSample` bypasses built-in sampling and is easy to misuse; heap-name uniqueness is advisory only and left to callers.
- Study notes: comments clearly distinguish “heap” as allocator identity, not memory region, and recommend domain-qualified heap names such as `"dev.perfetto.largeobjects"`.
