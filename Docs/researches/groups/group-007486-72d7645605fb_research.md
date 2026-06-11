## `sources/perfetto/src/base/unix_socket_unittest.cc`
- Purpose: broad behavioral and regression suite for `base::UnixSocket`/`UnixSocketRaw`; exercises connection lifecycle, data transfer, FD passing, shared memory, sockaddr formatting, timeouts, peer credentials, CLOEXEC, vsock, and filesystem/abstract Unix socket handling.
- Important symbols/config: `MockEventListener` adapts `OnNewIncomingConnection(std::unique_ptr<UnixSocket>)` into gMock-friendly raw-pointer expectations; `UnixSocketTest` uses `TestTaskRunner`; `SKIP_IF_VSOCK_LOOPBACK_NOT_SUPPORTED()` gates Linux/Android vsock tests.
- Dependencies/integration: depends on `perfetto/ext/base/unix_socket.h`, `TestTaskRunner`, `ipc::TestSocket`, `Pipe`, `PeriodicTask`, temp file/dir helpers, and OS syscalls (`fork`, `mmap`, `sigaction`, `connect`, `fcntl`, `setsockopt`).
- Risks/study notes: tests encode many cross-platform quirks explicitly, e.g. Windows delayed disconnect detection, spurious EOF `OnDataAvailable`, macOS timeout `EINVAL`, Linux-only peer PID/vsock/abstract socket semantics. This file is effectively a compatibility spec for socket-layer edge cases.

## `sources/perfetto/src/base/unix_task_runner.cc`
- Purpose: event loop implementation for `UnixTaskRunner`, multiplexing immediate tasks, delayed tasks, and file-descriptor watches over `poll()` or `WaitForMultipleObjects()`.
- Important symbols/config: `Run()` drives the main loop; `WakeUp()` uses internal `event_`; `UpdateWatchTasksLocked()` rebuilds `poll_fds_`; `PostFileDescriptorWatches()` posts callbacks and suppresses duplicate readiness; `RunFileDescriptorWatch()` re-enables watched descriptors after callback scheduling.
- Dependencies/integration: uses `perfetto/ext/base/unix_task_runner.h`, `watchdog` guard hooks, platform blocking annotations, `MaybeRtMutex`, and the `TaskRunner` interface contract.
- Risks/study notes: correctness depends on thread affinity (`PERFETTO_DCHECK_THREAD`), careful lock boundaries, and OS-specific pending-watch handling. On Unix, negative fds temporarily disable `poll`; on Windows, fairness is manual because wait APIs surface only one signaled handle.

## `sources/perfetto/src/base/utils.cc`
- Purpose: cross-platform base utilities: page-size caching, allocator purge on Android, env var helpers, daemonization, executable path discovery, aligned allocation, MTE state query, and hex dumping.
- Important symbols/config: `internal::g_cached_page_size` and `GetSysPageSizeSlowpath()` cache page size; `CheckCpuOptimizations()` is a constructor-time x86 feature gate behind `PERFETTO_X64_CPU_OPT`; `Daemonize()` double-purposes a `Pipe` to synchronize parent/child detachment.
- Dependencies/integration: pulls in build flags, file/pipe/string helpers, `GetBootTimeNs/GetWallTimeNs`, OS APIs (`fork`, `setsid`, `readlink`, `_NSGetExecutablePath`, `GetModuleFileNameA`, `prctl`, `posix_memalign`, `_aligned_malloc`).
- Risks/study notes: several behaviors are platform-conditional and fail-hard via `PERFETTO_CHECK/FATAL`. Android allocator purge uses `dlsym(mallopt)` for SDK compatibility. CPU feature enforcement is ABI-relevant because unsupported CPUs exit at process startup.

## `sources/perfetto/src/base/utils_unittest.cc`
- Purpose: unit coverage for generic utility helpers such as `ArraySize`, pipe/file IO wrappers, EINTR retry macro behavior, alignment, hex dump formatting, file copying, file sizing, and Windows `OpenFstream` binary-mode semantics.
- Important symbols/config: `PipeBlockingRW` stress-tests blocking pipe reads/writes with randomized chunking; `EintrWrapper` validates `PERFETTO_EINTR`; `CopyFileContents` cases check offset preservation and special-file handling.
- Dependencies/integration: uses temp files/dirs, platform file APIs, signals/fork on POSIX, and `test/status_matchers.h` for `Status` assertions.
- Risks/study notes: tests document subtle contracts more than algorithmic complexity, especially “preserve source fd offset”, “read zero-length special files”, and Windows always-binary `FILE*` behavior.

## `sources/perfetto/src/base/uuid.cc`
- Purpose: generates and formats Perfetto UUIDs; intentionally not RFC4122-compliant because some call sites overwrite LSB bits for trace lookup convenience.
- Important symbols/config: `Uuidv4()` seeds `std::seed_seq` from boot time, wall time, code ASLR, and stack ASLR; `Uuid::ToPrettyString()` formats bytes in reversed storage order into canonical hex-with-dashes text.
- Dependencies/integration: uses `GetBootTimeNs`, `GetWallTimeNs`, and `ArraySize`; relies on `Uuid` storage/layout from `perfetto/ext/base/uuid.h`.
- Risks/study notes: entropy is collision-avoidance oriented, not cryptographic. The byte-order reversal in `ToPrettyString()` is important when comparing storage vs printed form.

## `sources/perfetto/src/base/uuid_unittest.cc`
- Purpose: validates `Uuid` blank/default state, uniqueness across calls, string round-trip, `lsb/msb` setters, pretty formatting, and truthiness semantics.
- Important symbols/config: `LsbMsbConstructor`/`UuidToPrettyString` pin canonical expected formatting; disabled tests probe bit-distribution and large-space collision behavior.
- Dependencies/integration: depends on `Uuidv4`, logging/time for long-running diagnostics, and gtest.
- Risks/study notes: disabled tests signal intended statistical expectations but are too expensive/noisy for normal CI; practical contract is formatting and non-equality between successive generations.

## `sources/perfetto/src/base/version.cc`
- Purpose: exposes runtime version strings, optionally backed by generated build metadata.
- Important symbols/config: `PERFETTO_VERSION_GEN` toggles inclusion of `perfetto_version.gen.h`; `GetVersionString()` lazily formats `"Perfetto <code> (<scm_revision>)"` into a leaked static heap buffer.
- Dependencies/integration: build system must generate `PERFETTO_VERSION_STRING()` / `PERFETTO_VERSION_SCM_REVISION()` macros when enabled.
- Risks/study notes: fallback version is `"v0.0"` plus `"unknown"` revision. Uses `new` once and never frees by design.

## `sources/perfetto/src/base/virtual_destructors.cc`
- Purpose: central translation unit defining out-of-line virtual destructor(s) for interface types to satisfy `-Wweak-vtables`.
- Important symbols/config: currently only `TaskRunner::~TaskRunner() = default;`.
- Dependencies/integration: pairs with `perfetto/base/task_runner.h`; reduces need for one `.cc` per abstract interface.
- Risks/study notes: low logic content; ABI-relevant because it anchors vtable emission for the current build target.

## `sources/perfetto/src/base/vm_sockets.h`
- Purpose: portability shim for VM socket (`AF_VSOCK`) definitions on Linux/Android-family builds.
- Important symbols/config: prefers QNX `<vm_sockets.h>`, then system `<linux/vm_sockets.h>`, else defines fallback `AF_VSOCK` and `sockaddr_vm`.
- Dependencies/integration: used by socket code that wants vsock support without assuming kernel headers are present.
- Risks/study notes: fallback struct layout must match UAPI expectations; only compiled on Linux/Android gated builds.

## `sources/perfetto/src/base/waitable_event.cc`
- Purpose: simple condition-variable based wait/notify primitive counting notifications.
- Important symbols/config: `Wait(uint64_t notifications)` blocks until `notifications_ >= notifications`; `Notify()` increments the counter and wakes all waiters.
- Dependencies/integration: implementation of `perfetto/ext/base/waitable_event.h`.
- Risks/study notes: notification count is monotonic and not reset, so callers wait on ordinal notification numbers rather than one-shot events. Thread-safety annotations are manually suppressed around `std::unique_lock` usage.

## `sources/perfetto/src/base/watchdog_posix.cc`
- Purpose: POSIX/Linux watchdog implementation handling fatal timers plus CPU and RSS guardrails, with optional fatal-handler callback before forced abort.
- Important symbols/config: `Watchdog::Start`, `CreateFatalTimer`, `SerializeLogsAndKillThread`, `ReadProcStat`, `CheckMemory_Locked`, `CheckCpu_Locked`, and `WindowedInterval`; enabled only with `PERFETTO_WATCHDOG`.
- Dependencies/integration: uses `timerfd`, `/proc/self/stat`, `poll`, crash keys, process/thread time helpers, `TaskRunner` for fatal-handler posting, and `IsSyncMemoryTaggingEnabled()` to suppress memory-guardrail kills under sync MTE.
- Risks/study notes: heavily Linux-centric despite file name saying “posix”; non-Linux paths mostly no-op. Correctness depends on timerfd rearming, stable `/proc/self/stat` parsing, and signal delivery with `tgkill`. Fatal handler is one-shot and followed by a grace-period fail-safe abort.

## `sources/perfetto/src/base/watchdog_posix_unittest.cc`
- Purpose: focused parser test for `/proc/self/stat` decoding used by the watchdog.
- Important symbols/config: `ParseProcStat` writes a representative stat line into a temp file and verifies `utime`, `stime`, and `rss_pages`.
- Dependencies/integration: covers `ReadProcStat` via `watchdog_posix.h`, temp file utilities, and gtest.
- Risks/study notes: narrow but important because the production parser relies on fragile positional `sscanf` fields.

## `sources/perfetto/src/base/watchdog_unittest.cc`
- Purpose: behavioral tests for watchdog timers, CPU/memory guardrails, signal-delivery targeting, and fatal-handler callback posting.
- Important symbols/config: `TestWatchdog` disables the kill fail-safe for testing; `CapturingTaskRunner` records posted fatal-handler tasks; several `EXPECT_DEATH` tests assert actual crash paths.
- Dependencies/integration: uses `PagedMemory`, `TaskRunner`, thread utils, signals, and the public watchdog API.
- Risks/study notes: tests intentionally manipulate process-global `SIGABRT` handlers and rely on timing. `FatalHandlerRunsBeforeKill` documents new integration behavior: handler is posted once before kill escalation.

## `sources/perfetto/src/base/weak_ptr_unittest.cc`
- Purpose: verifies `WeakPtr`/`WeakPtrFactory` copy, move, truthiness, and invalidation-on-destruction semantics.
- Important symbols/config: `WeakClass` holds `WeakPtrFactory<WeakClass>`; test checks copied and moved weak pointers all null after owner reset.
- Dependencies/integration: covers `perfetto/ext/base/weak_ptr.h`.
- Risks/study notes: no threading coverage; this is ownership-lifetime semantics only.

## `sources/perfetto/src/base/weak_runner.cc`
- Purpose: wrapper that posts tasks through a `TaskRunner` but suppresses execution after `WeakRunner` destruction.
- Important symbols/config: `destroyed_` is a shared `bool` flag captured into posted lambdas; both immediate and delayed posts short-circuit if owner is gone.
- Dependencies/integration: depends on `base::TaskRunner`; likely used to avoid use-after-free patterns without requiring full weak-pointer-enabled task runners.
- Risks/study notes: `shared_ptr<bool>` is simple but not synchronized beyond ordinary shared ownership; the design assumes task execution and destruction races are adequately covered by reading/writing a plain `bool` after shared lifetime extension.

## `sources/perfetto/src/bigtrace/orchestrator/BUILD.gn`
- Purpose: GN target definition for the Bigtrace orchestrator executable.
- Important symbols/config: build is gated by `enable_perfetto_trace_processor`, `enable_perfetto_trace_processor_sqlite`, and `enable_perfetto_grpc`; target `orchestrator_main` includes orchestrator core plus task/address pool helpers.
- Dependencies/integration: links gRPC, Bigtrace proto/grpc targets, `src/base`, and `src/base/threading`.
- Risks/study notes: no tests defined here; feature availability is entirely compile-time gated.

## `sources/perfetto/src/bigtrace/orchestrator/orchestrator_impl.cc`
- Purpose: gRPC orchestrator service implementation that fans out one SQL query across many trace workers and streams aggregated per-trace responses back to the client.
- Important symbols/config: `ExecuteQueryOnTrace`, `ThreadRunLoop`, and `OrchestratorImpl::Query`; per-request concurrency is dynamically resized based on global active query count and `max_query_concurrency_`.
- Dependencies/integration: depends on worker gRPC stub, `ResizableTaskPool`, `TraceAddressPool`, `base::OnScopeExit`, and `base::SleepMicroseconds`.
- Risks/study notes: shared `grpc::Status`, shared response buffer, and query-count state are mutex-protected but cancellation/error propagation is coarse. Buffer draining intentionally batches writes to reduce `ServerWriter` contention. A worker error aborts the whole query.

## `sources/perfetto/src/bigtrace/orchestrator/orchestrator_impl.h`
- Purpose: declaration of the orchestrator gRPC service class and concurrency limit defaults.
- Important symbols/config: unnamed-namespace `kDefaultMaxQueryConcurrency = 8`; members include worker `stub_`, `max_query_concurrency_`, `query_count_`, and `query_count_mutex_`.
- Dependencies/integration: derives from generated `protos::BigtraceOrchestrator::Service`; includes worker/orchestrator grpc headers and `thread_pool.h`.
- Risks/study notes: `pool_` is declared but unused in the visible implementation, suggesting dead state or an incomplete refactor.

## `sources/perfetto/src/bigtrace/orchestrator/orchestrator_main.cc`
- Purpose: CLI entrypoint that parses orchestrator options, builds a load-balanced gRPC channel to workers, instantiates `OrchestratorImpl`, and serves gRPC.
- Important symbols/config: `CommandLineOptions`, `ParseCommandLineOptions`, `OrchestratorMain`; supports either `-w/-p/-n` generated worker addresses or `-l` explicit list, plus optional name resolution scheme and concurrency pool size.
- Dependencies/integration: uses Perfetto getopt/status helpers, gRPC channel/server APIs, and `base::Join`.
- Risks/study notes: CLI validation is minimal and relies on `atoi`; help text says `thread_pool_size` but runtime value is passed as `max_query_concurrency`. The gRPC client uses `round_robin` with unlimited receive size.

## `sources/perfetto/src/bigtrace/orchestrator/resizable_task_pool.cc`
- Purpose: manages a per-query set of worker threads that can be resized upward/downward.
- Important symbols/config: `Resize()` cancels and joins excess threads or constructs new `ThreadWithContext` instances; `JoinAll()` joins all remaining threads.
- Dependencies/integration: relies on `ThreadWithContext` from the header and the orchestrator’s cancellation strategy.
- Risks/study notes: shrink path assumes `Cancel()` is safe and sufficient for thread exit. No destructor is shown, so callers must explicitly `JoinAll()` to avoid leaking joinable threads.

## `sources/perfetto/src/bigtrace/orchestrator/resizable_task_pool.h`
- Purpose: declares thread wrapper plus resizable task-pool abstraction used by the orchestrator.
- Important symbols/config: `ThreadWithContext` owns `grpc::ClientContext`, `std::thread`, cancel flag, and cancellation helpers; `ResizableTaskPool` stores the callback and vector of contextual threads.
- Dependencies/integration: tightly coupled to gRPC cancellation through `ClientContext::TryCancel`.
- Risks/study notes: `Cancel()` dereferences `client_context` without null check, so callers rely on thread code having already installed a context before shrink/cancel. The header comments clarify fair-share preemption is the design goal.

## `sources/perfetto/src/bigtrace/orchestrator/trace_address_pool.cc`
- Purpose: thread-safe pool of remaining trace addresses for a query, with support for requeueing cancelled work.
- Important symbols/config: `Pop()` removes from the back and increments `running_queries_`; `MarkCancelled()` decrements running count and requeues the trace; `RemainingCount()` sums queued plus in-flight work.
- Dependencies/integration: used by orchestrator worker threads to distribute traces and preserve unfinished work during cancellation/preemption.
- Risks/study notes: there is no non-cancel completion path decrementing `running_queries_` in this file, so the visible design relies on overall query lifecycle rather than exact in-flight accounting. That makes `RemainingCount()` semantics worth tracing carefully against orchestrator logic.

## `sources/perfetto/src/bigtrace/orchestrator/trace_address_pool.h`
- Purpose: declaration of the trace-address pool abstraction.
- Important symbols/config: stores `trace_addresses_`, `trace_addresses_lock_`, and `running_queries_`.
- Dependencies/integration: independent helper used by orchestrator worker threads.
- Risks/study notes: API is intentionally small; understanding `running_queries_` invariants is necessary before modifying scheduling behavior.

## `sources/perfetto/src/bigtrace/worker/BUILD.gn`
- Purpose: GN target for the Bigtrace worker executable.
- Important symbols/config: gated by trace processor + sqlite + grpc enablement; target `worker_main` includes service implementation and links repository policy loaders.
- Dependencies/integration: depends on `cpp_httplib`, gRPC, trace processor RPC serialization, worker proto targets, and `repository_policies`.
- Risks/study notes: build graph shows workers embed trace loading and trace processing directly rather than delegating to an external service.

## `sources/perfetto/src/bigtrace/worker/repository_policies/BUILD.gn`
- Purpose: GN source set for trace-loading policy implementations.
- Important symbols/config: target `repository_policies` includes GCS, local filesystem, and abstract loader interface files; assert requires grpc and trace processor support.
- Dependencies/integration: links HTTP client, gRPC, trace processor core/RPC/JSON utilities, and `src/base`.
- Risks/study notes: this is the extension point for adding more repositories/object stores.

## `sources/perfetto/src/bigtrace/worker/repository_policies/gcs_trace_processor_loader.cc`
- Purpose: loads a trace into a `TraceProcessor` by fetching a GCS access token from GCE metadata and streaming trace bytes from Google Cloud Storage.
- Important symbols/config: hard-coded metadata and GCS endpoints; `LoadTraceProcessor()` builds a `TraceProcessor`, fetches JSON token, downloads via `httplib`, and feeds chunks into `tp->Parse`.
- Dependencies/integration: uses `cpp-httplib`, trace-processor JSON parsing, and the `TraceProcessorLoader` interface.
- Risks/study notes: error handling is thin. `auth_response`/`trace_response` are dereferenced without visible null checks, parse status from `tp->Parse` is ignored, and this assumes the process is running with metadata-server access and a default service account.

## `sources/perfetto/src/bigtrace/worker/repository_policies/gcs_trace_processor_loader.h`
- Purpose: declaration of the GCS-backed trace loader.
- Important symbols/config: `GcsTraceProcessorLoader` overrides `LoadTraceProcessor`.
- Dependencies/integration: plugs into `WorkerImpl` registry under the `/gcs` prefix.
- Risks/study notes: interface surface is intentionally narrow; all policy details live in the `.cc`.

## `sources/perfetto/src/bigtrace/worker/repository_policies/local_trace_processor_loader.cc`
- Purpose: loads a local trace file into a new `TraceProcessor`.
- Important symbols/config: `LoadTraceProcessor()` creates a default `trace_processor::Config`, then delegates actual loading to `trace_processor::ReadTrace`.
- Dependencies/integration: simplest `TraceProcessorLoader` implementation; used for `/local` worker prefix.
- Risks/study notes: inherits whatever path handling and validation `WorkerImpl` and `ReadTrace` provide; no extra sandboxing is visible here.

## `sources/perfetto/src/bigtrace/worker/repository_policies/local_trace_processor_loader.h`
- Purpose: declaration of the local-filesystem trace loader.
- Important symbols/config: single `LoadTraceProcessor` override.
- Dependencies/integration: plugs into worker registry.
- Risks/study notes: low complexity; local path semantics are enforced by caller.

## `sources/perfetto/src/bigtrace/worker/repository_policies/trace_processor_loader.cc`
- Purpose: out-of-line virtual destructor definition for the loader interface.
- Important symbols/config: `TraceProcessorLoader::~TraceProcessorLoader() = default;`.
- Dependencies/integration: anchors vtable for policy subclasses.
- Risks/study notes: minimal, ABI-only role.

## `sources/perfetto/src/bigtrace/worker/repository_policies/trace_processor_loader.h`
- Purpose: abstract interface for loading traces from different backends into `TraceProcessor` instances.
- Important symbols/config: pure virtual `LoadTraceProcessor(const std::string& path)`.
- Dependencies/integration: worker dispatches on path prefix to a registered `TraceProcessorLoader`.
- Risks/study notes: contract returns a fully loaded processor, so implementations own both transport and ingestion concerns.

## `sources/perfetto/src/bigtrace/worker/worker_impl.cc`
- Purpose: gRPC worker service that validates a trace URI prefix, loads the trace, executes a SQL query, and returns serialized query results.
- Important symbols/config: `WorkerImpl::QueryTrace`; registry-based prefix dispatch (`/gcs`, `/local`); result serialization via `trace_processor::QueryResultSerializer`.
- Dependencies/integration: depends on trace loaders, trace processor query API, and generated worker protos.
- Risks/study notes: cancellation path is subtle and likely flawed in the visible code: it loops on `!execute_query_thread.joinable()` even though a started `std::thread` is joinable immediately, so the intended repeated `InterruptQuery()` behavior may not run as described. The main loop also busy-checks `IsCancelled()`/`is_thread_done` without sleeping when the query is running.

## `sources/perfetto/src/bigtrace/worker/worker_impl.h`
- Purpose: declaration of the worker gRPC service and its loader registry.
- Important symbols/config: constructor takes `unordered_map<std::string, std::unique_ptr<TraceProcessorLoader>> registry`.
- Dependencies/integration: derives from generated `protos::BigtraceWorker::Service`.
- Risks/study notes: registry ownership is exclusive to the worker instance; prefixes are part of the worker’s external API contract.

## `sources/perfetto/src/bigtrace/worker/worker_main.cc`
- Purpose: worker CLI entrypoint that configures the trace-loader registry, starts the gRPC server, and blocks serving requests.
- Important symbols/config: `ParseCommandLineOptions` supports `--socket`; default listen address is `127.0.0.1:5052`; registry hardcodes `/gcs` and `/local`.
- Dependencies/integration: wires `GcsTraceProcessorLoader`, `LocalTraceProcessorLoader`, `WorkerImpl`, and gRPC `ServerBuilder`.
- Risks/study notes: CLI error handling is permissive; invalid args only log usage and continue. No auth/TLS is configured for the gRPC server.

## `sources/perfetto/src/ipc/BUILD.gn`
- Purpose: build graph for Perfetto’s internal IPC layer, split into `client`, `host`, `common`, fuzzers, tests, proto generation, and a merged `perfetto_ipc` component target.
- Important symbols/config: hard `assert(enable_perfetto_ipc)`; visibility differs for static-library vs component builds; `perfetto_proto_library("test_messages_@TYPE@")` generates test protos for `ipc`, `zero`, and `cpp`.
- Dependencies/integration: core deps are `../base`, `../base:unix_socket`, generated wire-protocol protos, and public include targets.
- Risks/study notes: Bazel-specific `perfetto_ipc` fusion exists because Bazel lacks a GN `source_set` equivalent. This file is the authoritative layering definition for IPC client/host/common separation.

## `sources/perfetto/src/ipc/buffered_frame_deserializer.cc`
- Purpose: bounded streaming deserializer for length-prefixed protobuf IPC frames over `SOCK_STREAM`.
- Important symbols/config: `BeginReceive()` allocates paged buffer lazily and returns remaining writable space; `EndReceive()` parses `[uint32_le size][payload]` frames, handles fragmentation/coalescing, caps oversized frames, and `madvise`s unused pages; `Serialize()` prepends the size header.
- Dependencies/integration: uses `PagedMemory`, system page size utilities, and generated `IPCFrame`.
- Risks/study notes: this is protocol-critical and memory-safety-sensitive. It tolerates unparsable payloads by dropping them silently in `DecodeFrame()`. Capacity must be page-aligned and is a hard DoS boundary.

## `sources/perfetto/src/ipc/buffered_frame_deserializer.h`
- Purpose: public interface and design notes for the IPC frame deserializer.
- Important symbols/config: `ReceiveBuffer`, `BeginReceive`, `EndReceive`, `PopNextFrame`, `Serialize`; default capacity is `kIPCBufferSize`.
- Dependencies/integration: shared by IPC host and client; ties wire format to protobuf `IPCFrame`.
- Risks/study notes: header comment is unusually valuable: it states the stream-fragmentation problem, desired invariants, and why a virtually contiguous paged buffer is used instead of scattered reads.

## `sources/perfetto/src/ipc/buffered_frame_deserializer_fuzzer.cc`
- Purpose: fuzz target feeding arbitrary bytes into `BufferedFrameDeserializer` in maximal chunks.
- Important symbols/config: loops `BeginReceive()`/`EndReceive()` until input exhausted or oversized-frame rejection occurs.
- Dependencies/integration: exercises parsing robustness with libFuzzer entrypoint `LLVMFuzzerTestOneInput`.
- Risks/study notes: fuzz target does not inspect decoded frames; it is a crash/UB harness rather than semantic oracle.

## `sources/perfetto/src/ipc/buffered_frame_deserializer_unittest.cc`
- Purpose: extensive functional tests for frame fragmentation, coalescing, empty payloads, oversize rejection, recovery after garbage payloads, and capacity-boundary behavior.
- Important symbols/config: `GetSimpleFrame()` synthesizes exact-size valid frames; `FrameEq()` compares serialized payloads; tests mirror the implementation’s A/B/C/D fragmentation cases.
- Dependencies/integration: uses generated `wire_protocol.gen.h` and base endian helpers.
- Risks/study notes: this file is the best executable specification for expected buffering semantics, especially “no memmove in whole-frame fast path” and “recover after unparsable frames”.

## `sources/perfetto/src/ipc/client_impl.cc`
- Purpose: client-side IPC implementation on top of `UnixSocket`, handling service binding, method invocation, reconnection, frame decode/encode, FD passing, and reply dispatch.
- Important symbols/config: `TryConnect`, `BindService`, `BeginInvoke`, `SendFrame`, `OnConnect`, `OnDisconnect`, `OnDataAvailable`, `OnFrameReceived`, `OnBindServiceReply`, `OnInvokeMethodReply`; `queued_requests_` tracks outstanding bind/invoke operations by request id.
- Dependencies/integration: uses `ServiceProxy`, `TaskRunner`, `UnixSocket`, `BufferedFrameDeserializer`, weak pointers, and generated wire protocol. Reconnection optionally combines delayed backoff with `WatchUnixSocketCreation`.
- Risks/study notes: send path is explicitly blocking, so caller backpressure is unresolved. Lifetime correctness depends on weak pointers and `invoking_method_reply_` guard. Disconnect handling rejects queued binds/invokes asynchronously through service proxies.

## `sources/perfetto/src/ipc/client_impl.h`
- Purpose: declaration of the concrete IPC client and its internal request bookkeeping.
- Important symbols/config: `QueuedRequest` stores request type, id, service proxy, and method name; member state includes reconnect controls, socket, deserializer, pending fd, binding maps, and `WeakPtrFactory<Client>`.
- Dependencies/integration: implements both `ipc::Client` and `base::UnixSocket::EventListener`.
- Risks/study notes: `socket_name_` is a raw `const char*`, so lifetime is assumed to outlive the client. `WeakPtrFactory<Client>` is intentionally last to enforce destruction ordering.

## `sources/perfetto/src/ipc/client_impl_unittest.cc`
- Purpose: end-to-end-ish tests for `ClientImpl` using a fake host, fake generated proxy, and `TestTaskRunner`.
- Important symbols/config: `FakeHost` simulates bind/invoke replies, streaming replies, suppressible replies, and FD passing; tests cover bind/invoke success, streaming, drop-reply flag, disconnect races, bind queuing, duplicate binding, and host-unreachable cases.
- Dependencies/integration: ties together `ClientImpl`, `UnixSocket`, `BufferedFrameDeserializer`, temp files, generated test protos, and gMock sequencing.
- Risks/study notes: this file documents IPC semantics more clearly than the implementation, especially callback dropping on destroyed proxies/clients and expected disconnect propagation.

## `sources/perfetto/src/ipc/deferred.cc`
- Purpose: move-only callback holder for asynchronous IPC results, automatically rejecting unresolved callbacks on destruction.
- Important symbols/config: `DeferredBase::Resolve`, `Reject`, `Bind`, move ctor/assignment, and `Move`; `Resolve` clears the callback only when `has_more()` is false, enabling streaming replies.
- Dependencies/integration: used by IPC service/proxy invocation machinery with `AsyncResult<ProtoMessage>`.
- Risks/study notes: destructor-triggered rejection is a central lifetime guarantee. The class treats missing callbacks as programmer error (`DFATAL`) on `Resolve`, but silent no-op is not allowed.
