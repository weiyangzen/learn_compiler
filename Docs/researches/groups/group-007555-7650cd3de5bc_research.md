## `sources/perfetto/src/tracing/ipc/service/consumer_ipc_service.cc`
- Purpose: IPC-facing adapter for remote consumers; maps each IPC client to a `RemoteConsumer` and forwards `ConsumerPort` RPCs into `TracingService::ConsumerEndpoint`.
- Important symbols: `GetConsumerForCurrentRequest()` lazily connects a consumer using `uid`; `EnableTracing`, `ReadBuffers`, `Flush`, `QueryServiceState`, `QueryCapabilities`, `CloneSession` bridge major consumer APIs; `OnQueryServiceCallback()` chunks oversized `TracingServiceState` replies; `RemoteConsumer::OnTraceData()` chunks large trace packets by slice and uses `last_slice_for_packet` for reassembly.
- Dependencies/integration: relies on IPC client metadata and FD passing (`ipc::Service::client_info()`, `TakeReceivedFD()`), core tracing types (`TraceConfig`, `TracePacket`, `TraceStats`, `TracingServiceState`, `TracingServiceCapabilities`), and async reply wrappers from generated IPC code.
- Risks/study notes: several flows store one deferred response per remote consumer (`enable_tracing_response`, `read_buffers_response`, `attach_response`, etc.), so overlapping requests of the same kind would overwrite earlier handles; chunking logic assumes each `DataSourceDescriptor` and slice can fit within one IPC message; weak-pointer callbacks protect service destruction but make callback ordering worth tracing.

## `sources/perfetto/src/tracing/ipc/service/consumer_ipc_service.h`
- Purpose: declaration of the consumer-side IPC proxy service and its per-client `RemoteConsumer` bridge object.
- Important symbols: `RemoteConsumer` implements `Consumer` callbacks from core service; pending async response lists use `std::list` specifically to keep iterators stable for callbacks.
- Dependencies/integration: inherits generated `protos::gen::ConsumerPort`; owns `TracingService*` plus a `map<ClientID, unique_ptr<RemoteConsumer>>`; uses `base::WeakPtrFactory` for async callback safety.
- Risks/study notes: header documents the transport split clearly: core service is transport-agnostic, `ConsumerIPCService` only converts between IPC and endpoint callbacks.

## `sources/perfetto/src/tracing/ipc/service/producer_ipc_service.cc`
- Purpose: IPC-facing adapter for remote producers; accepts untrusted producer RPCs, validates initialization state, and forwards work into `TracingService::ProducerEndpoint`.
- Important symbols: `InitializeConnection()` is the main handshake, including SMB scraping mode, optional producer-provided shared memory adoption, `ClientIdentity` construction, and response flags like `use_shmem_emulation`; producer RPCs include `RegisterDataSource`, `CommitData`, `NotifyDataSourceStarted/Stopped`, `ActivateTriggers`, `GetAsyncCommand`, and `Sync`.
- Dependencies/integration: uses IPC transport metadata, OS-specific shared memory attachment (`PosixSharedMemory` vs `SharedMemoryWindows`), core types such as `CommitDataRequest`, `DataSourceDescriptor`, `DataSourceConfig`, and async command streaming through a long-lived `DeferredGetAsyncCommandResponse`.
- Risks/study notes: comments explicitly treat producers as compromised; `CommitData()` captures `resp` by reference and assumes endpoint callback is invoked inline, making that callback contract ABI-relevant; producer commands are dropped with only logging if async command stream is not yet bound.

## `sources/perfetto/src/tracing/ipc/service/producer_ipc_service.h`
- Purpose: declaration of the producer-side IPC proxy and nested `RemoteProducer` used by tracing service core.
- Important symbols: `RemoteProducer` implements service-to-producer callbacks like `SetupDataSource`, `StartDataSource`, `StopDataSource`, `OnTracingSetup`, `Flush`, and `ClearIncrementalState`; `pending_syncs_` stores deferred sync replies with stable addresses.
- Dependencies/integration: inherits generated `ProducerPort`; owns per-client `ProducerEndpoint`s and a `WeakPtrFactory` for async sync completion.
- Risks/study notes: the header shows the asymmetric design versus consumers: producers need a persistent back-channel (`GetAsyncCommand`) for service-driven commands.

## `sources/perfetto/src/tracing/ipc/service/relay_ipc_service.cc`
- Purpose: IPC service for relay clients, mainly for system-info caching and cross-machine clock synchronization.
- Important symbols: `InitRelay()` replies immediately, then creates/looks up a relay endpoint keyed by `(machine_id, client_id)` and caches serialized system info; `SyncClock()` captures host clock snapshots, converts client clocks from the request, and forwards a `PING` or `UPDATE` sync mode.
- Dependencies/integration: depends on `base::CaptureClockSnapshots()`, IPC client metadata, generated relay IPC messages, and `TracingService::RelayEndpoint`.
- Risks/study notes: requests are acknowledged before core-service work to reduce RTT; relay endpoints are lazily created on both RPCs, so session setup is tolerant of call order.

## `sources/perfetto/src/tracing/ipc/service/relay_ipc_service.h`
- Purpose: declaration of the relay IPC service and its relay-endpoint registry.
- Important symbols: `relay_endpoints_` is a `FlatHashMap<ClientID, unique_ptr<RelayEndpoint>>`; `ClockSnapshotRecords` is declared but unused in the visible implementation.
- Dependencies/integration: inherits generated `RelayPort`; keeps `TracingService*` and `WeakPtrFactory`.
- Risks/study notes: unused snapshot-record structure suggests either planned expansion or logic handled elsewhere; current visible implementation is intentionally thin.

## `sources/perfetto/src/tracing/ipc/service/service_ipc_host_impl.cc`
- Purpose: concrete host bootstrap for tracing IPC service; creates IPC listeners, tracing service instance, and exposes producer/consumer/optional relay IPC services.
- Important symbols: `CreateIpcHost()` normalizes `ListenEndpoint` variants; `ServiceIPCHost::CreateInstance()` constructs `ServiceIPCHostImpl`; `DoStart()` creates OS-specific shared memory factory, service instance, sets producer socket send timeout to `10 ms`, and exposes services.
- Dependencies/integration: binds `TracingService`, `ipc::Host`, `ProducerIPCService`, `ConsumerIPCService`, `RelayIPCService`, platform shared-memory implementations, and `TracingService::InitOpts`.
- Risks/study notes: startup fails if any producer or consumer port is null; producers intentionally get shorter blocking send timeouts than consumers because producer backpressure is treated as a disconnect condition.

## `sources/perfetto/src/tracing/ipc/service/service_ipc_host_impl.h`
- Purpose: declaration of the IPC host implementation for the tracing service.
- Important symbols: `Start()` takes multiple producer sockets plus one consumer socket; `DoStart()` and `Shutdown()` manage internal lifecycle; stores `vector<unique_ptr<ipc::Host>>` for producer ports.
- Dependencies/integration: derives from public `ServiceIPCHost` API in `perfetto/ext/tracing/ipc/service_ipc_host.h`.
- Risks/study notes: comments clarify this class is transport/bootstrap glue only; core IPC business logic lives in producer/consumer service adapters.

## `sources/perfetto/src/tracing/ipc/shared_memory_windows.cc`
- Purpose: Windows shared-memory implementation for Perfetto standalone IPC transport.
- Important symbols: `Create()` generates a random named file mapping, optionally inheritable; `Attach()` opens mapping by key; `AttachToHandleWithKey()` maps an already-owned handle; destructor unmaps with `UnmapViewOfFile`; `Factory::CreateSharedMemory()` delegates to `Create`.
- Dependencies/integration: uses Win32 APIs (`CreateFileMappingA`, `MapViewOfFile`, `OpenFileMappingA`, `VirtualQuery`) and `ScopedPlatformHandle`.
- Risks/study notes: size is inferred from `VirtualQuery().RegionSize`, so correctness depends on mapping behavior; failure paths log with `PERFETTO_PLOG` and return null rather than throwing.

## `sources/perfetto/src/tracing/ipc/shared_memory_windows.h`
- Purpose: declaration of the Windows `SharedMemory` subclass and factory.
- Important symbols: `Flags::kInheritableHandles`, `key()`, `handle()`, and static attach/create helpers; `start()` and `size()` implement the `SharedMemory` interface.
- Dependencies/integration: only compiled on Windows builds; intended for standalone Perfetto, not Chromium’s Mojo-backed transport.
- Risks/study notes: ABI surface includes named-key access, which matters for producer/service setup on Windows IPC.

## `sources/perfetto/src/tracing/platform.cc`
- Purpose: base/shared implementation for tracing platform abstractions.
- Important symbols: default destructors for `Platform` and `PlatformThreadLocalObject`; `Platform::Shutdown()` is a no-op here; `GetCurrentThreadId()` delegates to `base::GetThreadId()`; `PlatformThreadLocalObject::CreateInstance()` returns `internal::TracingTLS`; static `Platform::process_id_`.
- Dependencies/integration: ties generic tracing platform API to TLS implementation.
- Risks/study notes: real platform singleton creation is elsewhere; this file mainly defines common behavior and storage.

## `sources/perfetto/src/tracing/platform_fake.cc`
- Purpose: fake platform stub for builds that include client-library pieces without a usable runtime platform.
- Important symbols: `Platform::GetDefaultPlatform()` returns `nullptr`.
- Dependencies/integration: only includes public `perfetto/tracing/platform.h`.
- Risks/study notes: any code path assuming a non-null default platform must be guarded in configurations using this file.

## `sources/perfetto/src/tracing/platform_posix.cc`
- Purpose: POSIX-family `Platform` implementation with pthread TLS and thread-backed task runners.
- Important symbols: `PlatformPosix` singleton, `tls_key_`, custom TLS destructor workaround for re-entrant tracing teardown, `GetOrCreateThreadLocalObject()`, `CreateTaskRunner()`, `GetCurrentProcessName()`, and `Shutdown()` which deletes `this`.
- Dependencies/integration: uses `pthread_key_create/delete`, `ThreadTaskRunner`, `TracingTLS`, `/proc/self/cmdline` on Linux/Android, and `getprogname()` on Apple/FreeBSD.
- Risks/study notes: teardown semantics are subtle because TLS destruction can re-enter tracing; singleton persists after `GetDefaultPlatform()` and is not re-initializable post-shutdown.

## `sources/perfetto/src/tracing/platform_windows.cc`
- Purpose: Windows `Platform` implementation with manual thread-exit cleanup for TLS.
- Important symbols: `PlatformWindows::instance`, `TlsAlloc/TlsFree`, `OnThreadExit()`, `GetOrCreateThreadLocalObject()`, `CreateTaskRunner()`, `GetCurrentProcessName()`, and the TLS callback machinery in `.CRT$XLP` plus `/INCLUDE` linker pragmas.
- Dependencies/integration: Win32 TLS APIs, `ThreadTaskRunner`, `TracingTLS`, and loader-invoked TLS callbacks.
- Risks/study notes: thread cleanup depends on module being implicitly loaded at process startup; comments explicitly say TLS callbacks are not invoked for `LoadLibrary()`-loaded modules.

## `sources/perfetto/src/tracing/service/BUILD.gn`
- Purpose: build configuration for tracing service library, optional zlib compressor, unit tests, benchmarks, and a validator fuzzer.
- Important symbols/configuration: `source_set("service")` collects core service sources and proto/base deps; `enable_perfetto_zlib` gates `zlib_compressor`; `perfetto_unittest_source_set("unittests")` excludes `tracing_service_impl_unittest.cc` on Windows; `enable_perfetto_benchmarks` gates benchmark sources; `perfetto_fuzzer_test("packet_stream_validator_fuzzer")` wires fuzz target.
- Dependencies/integration: service target depends on tracing headers, protozero/filtering, core tracing service, base clock snapshots/version/regex, and Android-specific internals when enabled.
- Risks/study notes: this file is the authoritative visible map of which service components are platform-conditional and which tests/benchmarks exist for them.

## `sources/perfetto/src/tracing/service/clock.cc`
- Purpose: concrete clock dependency implementation for tracing service internals.
- Important symbols: `ClockImpl::GetBootTimeNs()` and `GetWallTimeNs()` delegate directly to `base::GetBootTimeNs()` / `base::GetWallTimeNs()`.
- Dependencies/integration: backs the injectable `Clock` interface used through `Dependencies`.
- Risks/study notes: trivial wrapper, useful mainly for tests/mocking and keeping time acquisition abstract.

## `sources/perfetto/src/tracing/service/clock.h`
- Purpose: clock abstraction for `TracingServiceImpl` dependencies.
- Important symbols: abstract `Clock`, convenience conversions to milliseconds/seconds via `duration_cast`, and concrete `ClockImpl`.
- Dependencies/integration: uses `perfetto/base/time.h`; sits in `perfetto::tracing_service` namespace unlike much of older service code.
- Risks/study notes: convenience methods centralize unit conversion and reduce duplicated chrono casting in service code.

## `sources/perfetto/src/tracing/service/dependencies.h`
- Purpose: injectable dependency bundle for `TracingServiceImpl`.
- Important symbols: `Dependencies` struct with `unique_ptr<Clock>` and `unique_ptr<Random>`.
- Dependencies/integration: directly couples the new clock/random abstractions to service construction or testing.
- Risks/study notes: visible scope is intentionally narrow; any additional injectable dependencies would likely land here.

## `sources/perfetto/src/tracing/service/histogram.h`
- Purpose: lightweight compile-time bucket histogram template for stats aggregation.
- Important symbols: `Histogram<thresholds...>`, overflow bucket (`kNumBuckets = thresholds + 1`), `Add`, `Merge`, `GetBucketThres/Count/Sum`, and constexpr `bucket_thres_` ending in `numeric_limits<HistValue>::max()`.
- Dependencies/integration: used by writer statistics in trace buffers; relies only on fixed arrays and `PERFETTO_DCHECK`.
- Risks/study notes: bucket assignment is linear over thresholds, which is simple and fine for small bucket counts; comments clarify inclusive threshold semantics.

## `sources/perfetto/src/tracing/service/histogram_unittest.cc`
- Purpose: unit coverage for histogram bucketing, merging, copying/moving, and aggregate correctness.
- Important symbols/tests: `SingleBucket`, `ThreeBuckets`, `Merge`, `CopyAndMoveOperators`, `Rand`.
- Dependencies/integration: uses `std::minstd_rand0` to validate that counts/sums over buckets preserve total count and sum.
- Risks/study notes: tests cover value semantics explicitly, which matters because histograms are stored in maps and merged across service stats paths.

## `sources/perfetto/src/tracing/service/metatrace_writer.cc`
- Purpose: drains base metatrace ring-buffer events into a tracing `TraceWriter`.
- Important symbols: `Enable()` registers a callback with `metatrace::Enable`, guarded by `started_`; `Disable()` tears down metatracing and writer ownership; `WriteAllAvailableEvents()` iterates ring-buffer records, emits `perfetto_metatrace` packets, and marks overruns; `WriteAllAndFlushTraceWriter()` flushes remaining events then the trace writer.
- Dependencies/integration: depends on `base::metatrace`, `TraceWriter`, `TaskRunner`, and protozero packet builders for `perfetto_metatrace`.
- Risks/study notes: only the first enabled instance succeeds because metatrace is global; event parsing depends on stable `type_and_id` encoding in metatrace records.

## `sources/perfetto/src/tracing/service/metatrace_writer.h`
- Purpose: declaration of reusable metatrace-to-trace-writer adapter.
- Important symbols: `kDataSourceName = "perfetto.metatrace"`, `Enable`, `Disable`, `WriteAllAndFlushTraceWriter`, thread checker, and weak-pointer factory.
- Dependencies/integration: designed for reuse outside the main service, e.g. other Perfetto components needing metatrace emission.
- Risks/study notes: class is explicitly non-copyable/non-movable and thread-affine.

## `sources/perfetto/src/tracing/service/packet_stream_validator.cc`
- Purpose: validates producer-supplied `TracePacket` byte streams at top-level field granularity, rejecting malformed packets and reserved/trusted fields.
- Important symbols: `kReservedFieldIds` lists forbidden top-level `TracePacket` fields; internal `ProtoFieldParserFSM` parses wire format incrementally across slices; `PacketStreamValidator::Validate()` feeds slices, tracks skip lengths for fixed/length-delimited fields, and logs parser state on failure.
- Dependencies/integration: uses `Slice` streams from producer data, protozero wire-format helpers, and generated `TracePacket` field numbers; designed as a fast path and called on untrusted producer output.
- Risks/study notes: only top-level fields are inspected, submessages are skipped wholesale; parser correctness and performance are both important, called out by the benchmark comment.

## `sources/perfetto/src/tracing/service/packet_stream_validator.h`
- Purpose: public declaration of trace-packet stream validation utility.
- Important symbols: single static `Validate(const Slices&)`.
- Dependencies/integration: interface is deliberately minimal and tied to `perfetto::Slice` abstractions.
- Risks/study notes: comment defines security model precisely: truncation, dangling bytes, and trusted fields are checked, but nested message semantics are not.

## `sources/perfetto/src/tracing/service/packet_stream_validator_benchmark.cc`
- Purpose: microbenchmark for validator throughput on realistic fragmented ftrace-like packets.
- Important symbols: `BM_PacketStreamValidator` builds a `TracePacket` with ~64 `sched_switch` events, serializes it, duplicates it 10 times, splits into 512-byte slices, and repeatedly validates.
- Dependencies/integration: uses `benchmark`, `protozero::HeapBuffered`, generated ftrace/test protozero builders, and `Slice::Allocate`.
- Risks/study notes: benchmark isolates validator cost by prebuilding packet bytes outside the measurement loop.

## `sources/perfetto/src/tracing/service/packet_stream_validator_fuzzer.cc`
- Purpose: fuzz harness for validator robustness against arbitrary fragmented byte streams.
- Important symbols: `LLVMFuzzerTestOneInput` interprets each leading byte as the next slice length, builds `Slices`, and calls `Validate()`.
- Dependencies/integration: libFuzzer entrypoint, `Slice` non-owning views, validator utility.
- Risks/study notes: harness exercises cross-slice parser state aggressively because fragmentation pattern is data-driven.

## `sources/perfetto/src/tracing/service/packet_stream_validator_unittest.cc`
- Purpose: functional tests for accepted/rejected packet streams.
- Important symbols/tests: validates empty/simple/complex packets, fragmentation handling, truncation/trailing garbage detection, and rejection of reserved fields like `trusted_uid`, `trusted_pid`, `machine_id`, `service_event`, `trace_provenance`, and `protovms`.
- Dependencies/integration: uses generated `protos::gen::TracePacket` and related trace/ftrace/perfetto message types.
- Risks/study notes: tests confirm rejection even when reserved fields are zero-valued, which matters for security because presence alone is prohibited.

## `sources/perfetto/src/tracing/service/random.cc`
- Purpose: concrete random dependency implementation for tracing service internals.
- Important symbols: `RandomImpl` wraps `std::minstd_rand` seeded in constructor and `std::uniform_real_distribution<double>` via `GetValue()`.
- Dependencies/integration: backs injectable `Random` abstraction through `Dependencies`.
- Risks/study notes: generator choice is simple and deterministic under seed control, good for reproducible tests rather than cryptographic use.

## `sources/perfetto/src/tracing/service/random.h`
- Purpose: abstract/random implementation declarations for service dependency injection.
- Important symbols: abstract `Random`, concrete `RandomImpl`, internal `prng_` and `dist_`.
- Dependencies/integration: local service utility in `perfetto::tracing_service`.
- Risks/study notes: interface returns `double`, so callers likely use probabilistic thresholds rather than integer ranges.

## `sources/perfetto/src/tracing/service/trace_buffer.h`
- Purpose: abstract interface for service-owned trace buffers plus shared stats/patching types.
- Important symbols: `OverwritePolicy` (`kOverwrite`, `kDiscard`), `BufType` (`kV1`, `kV2`, `kV1WithV2Shadow`), `Patch` with fixed 4-byte size tied to `SharedMemoryABI::kPacketHeaderSize`, `PacketSequenceProperties`, buffer read/write/clone/patch API, and `TraceBuffer_WriterStats` built on `Histogram`.
- Dependencies/integration: central contract between tracing service and concrete buffer implementations; carries trusted producer/client identity metadata with returned packets.
- Risks/study notes: comments define non-idempotent read semantics and out-of-band patching behavior; `InlineChunkHeaderSize` is an exposed ABI detail used by implementations/tests.

## `sources/perfetto/src/tracing/service/trace_buffer_benchmark.cc`
- Purpose: benchmarks write/read performance for `TraceBufferV1` and `TraceBufferV2`.
- Important symbols: `GenerateChunkTemplates()` prebuilds fake chunk payloads; `BM_TraceBuffer_WR_SingleWriter`, `BM_TraceBuffer_WR_MultipleWriters`, and `BM_TraceBuffer_RD`; `BmArgs()` supports functional-only mode via `BENCHMARK_FUNCTIONAL_TEST_ONLY`.
- Dependencies/integration: uses `FakePacketFragment`, `TraceBufferV1`, `TraceBufferV2`, `ClientIdentity`, and `TracePacket` reads.
- Risks/study notes: read benchmark repopulates buffer inside each iteration because reads consume state; bytes processed use nominal chunk size, not exact serialized payload, so compare trends more than absolute byte fidelity.

## `sources/perfetto/src/tracing/service/trace_buffer_v1.cc`
- Purpose: full implementation of the original ring-buffer trace store handling chunk copying, overwrites, patching, sequence-aware packet reads, cloning, and stats.
- Important symbols: `CopyChunkUntrusted()` is the main ingestion path and handles chunk completion, rewrites, alignment, wrap padding, overwrite/discard policy, and per-sequence last chunk tracking; `DeleteNextChunksFor()` removes overwritten records; `TryPatchChunkContents()` applies deferred packet-header patches; `BeginRead()`, `ReadNextTracePacket()`, `ReadAhead()`, and `ReadNextPacketInChunk()` reconstruct complete packets in per-sequence FIFO order despite fragmentation and chunk-ID wrapping; `CloneReadOnly()` snapshot-copies state.
- Dependencies/integration: tightly coupled to `SharedMemoryABI` chunk flags and packet size encoding, `PagedMemory`, `TracePacket`, `ClientIdentity`, `TraceStats`, feature flag `BUFFER_CLONE_PRESERVE_READ_ITER`, and `Histogram`-based writer stats.
- Risks/study notes: this is security- and ABI-sensitive code because producers are untrusted and chunk contents may change concurrently while copied; many paths record `abi_violations` rather than crashing; clone semantics changed per in-code note to preserve read iterators when the flag is enabled, which affects snapshot behavior.

## `sources/perfetto/src/tracing/service/trace_buffer_v1.h`
- Purpose: declaration and extensive design documentation for `TraceBufferV1`.
- Important symbols: packed 16-byte `ChunkRecord`, indexed `ChunkMeta` with read/complete flags, `SequenceIterator` for per-`{ProducerID,WriterID}` iteration with chunk-ID wrap handling, and enums `ReadAheadResult` / `ReadPacketResult`.
- Dependencies/integration: implements the abstract `TraceBuffer` contract atop `PagedMemory`, `std::map` index, and `ClientIdentity`/`TraceStats`.
- Risks/study notes: header comments are the best study guide for buffer semantics: overwrite vs discard, self-describing chunk layout, out-of-band patching, read ordering guarantees, and why sequence iteration must account for wrapped chunk IDs.
