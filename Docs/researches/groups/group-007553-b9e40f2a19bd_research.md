## `sources/perfetto/src/tracing/core/shared_memory_arbiter_impl.cc`
Purpose: producer-side coordinator for shared-memory chunk allocation, commit batching, startup-buffer binding, and optional shared-memory emulation. Core paths are `GetNewChunk()`, `UpdateCommitDataRequest()`, `FlushPendingCommitDataRequests()`, `CreateTraceWriterInternal()`, and startup-binding helpers.

Important symbols/config: `kMaxCommitDataRequestChunkSize`, reservation-ID encoding via `MakeTargetBufferIdForReservation()`, `default_page_layout`, `fully_bound_` vs `was_always_bound_`, batching flags `delayed_flush_scheduled_`/`immediate_flush_scheduled_`, and direct patching gates. Dependencies are `SharedMemoryABI`, `CommitDataRequest`, `TracingService::ProducerEndpoint`, `TaskRunner`, `TraceWriterImpl`, and `NullTraceWriter`.

Integration/risk notes: this is the ordering and backpressure choke point between writers and the service; it must preserve commit order across threads and avoid deadlocks on the IPC thread. Subtle areas are stall-mode behavior, placeholder buffer replacement for startup tracing, producer-side patching of in-flight chunks, and emulation-mode request splitting where chunk patches are only best-effort bounded.

## `sources/perfetto/src/tracing/core/shared_memory_arbiter_impl.h`
Purpose: declaration of the concrete `SharedMemoryArbiter` implementation plus the public testing hook `ForEachScrapableChunk()`. The header documents the bound/unbound startup-tracing state machine in detail.

Important symbols/config: `TargetBufferReservation`, `kInvalidBufferId`, `Stats`, `default_page_layout`, lock-protected state like `commit_data_req_`, `pending_writers_`, reservation maps, and direct-patching flags. Dependencies include tracing core ABI/types, `WeakPtr`, `MaybeRtMutex`, `IdAllocator`, and `TraceWriterImpl` friendship.

Integration/risk notes: the header makes the concurrency contract explicit: most mutable state is lock-protected, but producer-endpoint interaction must happen on the bound `TaskRunner`. The `ForEachScrapableChunk()` template is important for SMB scraping semantics: incomplete chunks are only readable when packet count proves at least one full packet exists.

## `sources/perfetto/src/tracing/core/shared_memory_arbiter_impl_unittest.cc`
Purpose: validates arbiter behavior across allocation/release, batching, emulation mode, startup tracing, shutdown, and writer-ID lifecycle. The tests are parameterized by page size to exercise ABI/layout assumptions.

Important symbols/config: `SharedMemoryArbiterImplTest`, startup-tracing subclass, `MockProducerEndpoint`, `TestTaskRunner`, and explicit use of `set_default_layout_for_testing()`. Tests cover ordering of `CommitData`, `RegisterTraceWriter`/`UnregisterTraceWriter`, scrape behavior, and reservation abort semantics.

Study/risk notes: this file is the best executable spec for “fully bound” transitions and for how target-buffer reservation IDs get resolved or zeroed on abort. There are TODOs for multithreaded coverage, so concurrency edge cases remain largely validated by reasoning rather than direct stress tests.

## `sources/perfetto/src/tracing/core/trace_packet.cc`
Purpose: small value-type implementation for storing a trace packet as one or more slices and producing raw bytes or a root-trace preamble. It mainly manages ownership/move behavior and serialization helpers.

Important symbols/config: `AddSlice`, `Clear`, `GetProtoPreamble()`, `GetRawBytes()`, and `buffer_index_for_stats_`. Dependencies are minimal: `protozero::proto_utils` for tag/varint encoding and base logging for assertions.

Integration/risk notes: this is a utility used for packet transport/storage rather than SMB coordination. The key invariant is that `size_` must remain the sum of slice sizes; `GetProtoPreamble()` assumes the root `Trace.packet` field tag fits in one byte.

## `sources/perfetto/src/tracing/core/trace_packet_unittest.cc`
Purpose: verifies slice accumulation, reconstruction, corruption detection, proto preamble encoding, move semantics, and `Clear()`. It uses generated protobuf types as the oracle for parse correctness.

Important symbols/config: tests `Simple`, `Sliced`, `Corrupted`, `GetProtoPreamble`, `MoveOperators`, and `Clear`. Dependencies are generated `Trace`, `TracePacket`, and `TestEvent` protos plus gtest.

Study notes: this file confirms `TracePacket` is intentionally a thin byte container, not a semantic protobuf wrapper. The preamble test is especially useful because it proves emitted bytes can be embedded directly into a serialized root `Trace` message.

## `sources/perfetto/src/tracing/core/trace_writer_for_testing.cc`
Purpose: in-memory `TraceWriter` implementation for tests, backed by `ScatteredHeapBuffer` instead of SMB. It writes packets with an explicit root-trace field preamble so the buffer is directly decodable as a sequence of `TracePacket`s.

Important symbols/config: `delegate_`, `stream_`, `cur_packet_`, `NewTracePacket()`, `FinishTracePacket()`, `GetAllTracePackets()`, and `GetOnlyTracePacket()`. Dependencies include protozero stream/root-message APIs and generated trace protos.

Integration/risk notes: unlike `TraceWriterImpl`, `Flush()` is synchronous and only validates packet finalization. `written()`/`drop_count()` currently return `0`, so this class is for content inspection rather than behavioral parity on stats.

## `sources/perfetto/src/tracing/core/trace_writer_for_testing.h`
Purpose: public declaration of the testing trace writer. It mirrors the `TraceWriter` interface while exposing helpers to retrieve decoded packets.

Important symbols/config: `GetAllTracePackets()`, `GetOnlyTracePacket()`, and internal `ScatteredHeapBuffer`/`ScatteredStreamWriter` members. Comments clarify the `TakeStreamWriter()` mode where the stream knows the true size and `cur_packet_->size_field()` becomes the start marker.

Study notes: use this header when a test needs protobuf output without producer/service/shared-memory machinery. The most important mental model is that packet lifetime is owned by the writer, while `TracePacketHandle` only borrows it.

## `sources/perfetto/src/tracing/core/trace_writer_impl.cc`
Purpose: concrete producer-side packet writer that streams protobuf bytes into SMB chunks, fragments packets across chunks, annotates size patches, and handles drop/stall behavior. This is the main write-path implementation behind `TraceWriter`.

Important symbols/config: `GetNewBuffer()`, `NewTracePacket()`, `FinishTracePacket()`, `Flush()`, `ReturnCompletedChunk()`, `FinalizeFragmentIfRequired()`, and `AnnotatePatch()`. Key state is `cur_chunk_`, `patch_list_`, `drop_packets_`, `retry_new_chunk_after_packet_`, `cur_chunk_packet_count_inflated_`, fragment pointers, and `first_packet_on_sequence_`.

Integration/risk notes: dependencies are tight with `SharedMemoryArbiterImpl`, `SharedMemoryABI`, and protozero’s fragmented-writing model. The most subtle logic is handling SMB exhaustion mid-fragment: invalidating size fields, switching to the garbage chunk, preserving service recovery markers, and later emitting `previous_packet_dropped`.

## `sources/perfetto/src/tracing/core/trace_writer_impl.h`
Purpose: declaration of the production `TraceWriter` implementation and its internal write-state machine. It also exposes test-only introspection through `drop_packets_for_testing()`.

Important symbols/config: inheritance from `TraceWriter`, `MessageFinalizationListener`, and `ScatteredStreamWriter::Delegate`; chunk/fragment bookkeeping; `patch_list_`; process-fork DCHECK via `process_id_`; and drop accounting via `drop_count_`. Dependencies span protozero streaming, tracing core types, and the arbiter.

Study/risk notes: the comments explain why root-message fragment sizing is handled here instead of by protozero. The biggest study point is separating logical packet boundaries from physical chunk boundaries and understanding how nested-message size patches survive chunk release.

## `sources/perfetto/src/tracing/core/trace_writer_impl_unittest.cc`
Purpose: extensive behavioral spec for packet writing, fragmentation, patching, dropping, scraping visibility, and flush behavior. It reconstructs packets from SMB plus patch IPCs to validate end-to-end correctness.

Important symbols/config: helpers `CopyPayloadAndApplyPatches()`, `GetPacketsFromShmemAndPatches()`, `GetFirstChunkBeingWritten()`, `GetChunkFragments()`, and `PatchKey`. Tests cover manual `TakeStreamWriter()`, nested-message patches, producer-vs-service patching, repeated exhaustion, garbage-chunk wrapping, and scrapable-packet count inflation.

Study/risk notes: this is the strongest source for understanding chunk flags like `kFirstPacketContinuesFromPrevChunk`, `kLastPacketContinuesOnNextChunk`, and `kChunkNeedsPatching`. It also shows intended recovery semantics when packets are partially lost, including how invalid sizes cause the service to discard fragments.

## `sources/perfetto/src/tracing/core/virtual_destructors.cc`
Purpose: centralizes out-of-line destructor definitions for tracing interfaces to satisfy `-Wweak-vtables`. It also provides a default no-op `Consumer::OnSessionCloned()`.

Important symbols/config: destructors for `Consumer`, `Producer`, `TracingService`, endpoints, `SharedMemory`, `SharedMemory::Factory`, and `SharedMemoryArbiter`. Dependencies are interface headers plus `tracing_service_state.gen.h`.

Integration notes: this file has no runtime logic beyond vtable anchoring. It matters for link/build hygiene, especially in mixed targets where pure-virtual interfaces are widely referenced.

## `sources/perfetto/src/tracing/data_source.cc`
Purpose: default implementations for `DataSourceBase` hooks plus internal TLS population/reset logic. It also implements startup-session adoption by normalizing config fields before comparison.

Important symbols/config: `CanAdoptStartupSession()`, `DataSourceType::PopulateTlsInst()`, and `DataSourceType::ClearIncrementalState()`. Dependencies include `TracingMuxer`, internal datasource state structs, feature flags, and generated `DataSourceConfig`.

Integration/risk notes: `PopulateTlsInst()` is where per-instance TLS gets its trace writer, startup reservation, incremental state, and optional custom TLS. The config-stripping in `CanAdoptStartupSession()` is easy to overlook but critical: startup setup lacks service-provided fields, so adoption uses a deliberately reduced equivalence relation.

## `sources/perfetto/src/tracing/debug_annotation.cc`
Purpose: tiny adapter that writes a `DebugAnnotation` into a `TracedValue` context. It exists to bridge the generic debug-annotation interface with traced-value serialization.

Important symbols/config: destructor and `WriteIntoTracedValue()`, which forwards to `Add(context.annotation_)`. Dependencies are `TracedValue` and the debug-annotation proto type.

Integration notes: behavior is intentionally minimal; the actual annotation content comes from subclass/implementation-specific `Add(...)`. This file mostly anchors the abstraction boundary.

## `sources/perfetto/src/tracing/event_context.cc`
Purpose: RAII wrapper around a track-event packet being populated. On destruction it flushes any buffered interned data into the trace packet before the packet finalizes.

Important symbols/config: constructor wiring `trace_packet_` and `event_`, destructor logic for `serialized_interned_data`, `AddDebugAnnotation()` overloads, and TLS user-data getters/setters. Dependencies include track-event interned-field helpers, `TracePacket` pbzero types, and TLS/incremental state internals.

Integration/risk notes: the destructor side effect is important: interned data is accumulated off-packet and appended only when the event context ends. If `trace_packet_` is moved away/null, that flush is skipped by design, so ownership flow matters.

## `sources/perfetto/src/tracing/interceptor.cc`
Purpose: out-of-line definitions for `InterceptorBase` types and the static registration entry point. `RegisterImpl()` delegates interceptor registration to `TracingMuxer`.

Important symbols/config: `InterceptorBase::~InterceptorBase()`, `ThreadLocalState::~ThreadLocalState()`, and `RegisterImpl(...)`. Dependency is mainly `internal::TracingMuxer`.

Integration notes: this is thin plumbing, but it establishes that interceptors are globally registered through muxer state rather than per-backend objects. Runtime behavior depends entirely on muxer-side storage and callback invocation.

## `sources/perfetto/src/tracing/internal/checked_scope.cc`
Purpose: debug-only scope validator that enforces single-active-scope nesting discipline. Parent scopes are deactivated while a child is alive and reactivated on reset/destruction.

Important symbols/config: `CheckedScope` ctor/dtor, `Reset()`, move ctor/assignment, and members `is_active_`, `parent_scope_`, `deleted_`. The implementation is compiled only under `PERFETTO_DCHECK_IS_ON()`.

Integration/risk notes: there is no release-build behavior, so it is purely a developer invariant checker. Move operations deliberately transfer liveness bookkeeping, which is important if these scopes are stored in movable RAII wrappers.

## `sources/perfetto/src/tracing/internal/in_process_tracing_backend.cc`
Purpose: backend that connects producers/consumers directly to an in-process `TracingService`. It lazily creates the service with `InProcessSharedMemory::Factory` and enables SMB scraping.

Important symbols/config: singleton `GetInstance()`, `ConnectProducer()`, `ConnectConsumer()`, and `GetOrCreateService()`. Dependencies are `TaskRunner`, `TracingService`, `ClientIdentity`, and `InProcessSharedMemory`.

Integration/risk notes: this backend shares process/thread context with the service, so deadlock comments around stall mode are especially relevant. The service is singleton-like per backend instance and reuses the caller’s task runner as its execution context.

## `sources/perfetto/src/tracing/internal/interceptor_trace_writer.cc`
Purpose: trace writer used by interceptors, emitting packets to a callback instead of SMB/service IPC. It maintains a trusted packet sequence ID and flushes completed packets into `TracePacketCallbackArgs`.

Important symbols/config: static `next_sequence_id_`, `NewTracePacket()`, `Flush()`, `FinishTracePacket()`, `written()`, and `bytes_written_`. Dependencies are interceptor interfaces, datasource static state, `TraceWriter`, and protozero packet buffering.

Integration/risk notes: `NewTracePacket()` implicitly flushes any previous packet, unlike SMB writers that can hold chunks. `Flush()` has a single-slice fast path and a stitched fallback; correctness depends on `cur_packet_` buffering all bytes until callback dispatch.

## `sources/perfetto/src/tracing/internal/interceptor_trace_writer_unittest.cc`
Purpose: verifies callback arguments, auto-added trusted sequence ID, large-packet handling, mixed message/manual-stream usage, and flush callback ordering for interceptor writers.

Important symbols/config: `InterceptorTraceWriterTest`, mock callback plumbing through static function indirection, and tests around `TakeStreamWriter()` and `Flush()`. Dependencies are gtest/gmock plus the interceptor writer header.

Study notes: these tests clarify the interceptor writer contract: packets are delivered only on flush/new-packet boundaries, all packets from one writer share a sequence ID, and callback ordering is strict enough to compose with flush completions.

## `sources/perfetto/src/tracing/internal/system_tracing_backend.cc`
Purpose: real system backend for IPC-based producer/consumer connections. It optionally creates producer-provided shared memory and an unbound arbiter before connecting via IPC clients.

Important symbols/config: `SystemProducerTracingBackend::ConnectProducer()`, `SystemConsumerTracingBackend::ConnectConsumer()`, build-flag guards, default socket helpers, and OS-specific shared-memory implementations. Dependencies are IPC client classes, tracing service constants, and platform shared-memory backends.

Integration/risk notes: producer setup is configuration-heavy: shmem size/page defaults are filled only when producer-provided SMB is enabled. Consumer support is compiled out behind `PERFETTO_SYSTEM_CONSUMER`, with a hard fatal otherwise.

## `sources/perfetto/src/tracing/internal/system_tracing_backend_fake.cc`
Purpose: stub implementation for targets where system tracing is unavailable. Both singleton getters immediately `PERFETTO_FATAL`.

Important symbols/config: fake `GetInstance()` methods for producer and consumer backends. Dependency is only base logging.

Integration notes: this is a link-time/platform fallback, not a runtime feature gate with graceful degradation. Any code path reaching it is treated as a build/configuration error.

## `sources/perfetto/src/tracing/internal/tracing_backend_fake.cc`
Purpose: unsupported backend that still satisfies tracing interfaces enough for the SDK to behave predictably when no real backend exists. It returns endpoints that connect/disconnect in controlled ways and no-op most operations.

Important symbols/config: `UnsupportedProducerEndpoint`, `UnsupportedConsumerEndpoint`, async `OnConnect`/`OnDisconnect` posting via `WeakPtrFactory`, and `TracingBackendFake::ConnectProducer/ConnectConsumer()`. Dependencies are endpoint interfaces, `TaskRunner`, and commit/flush callback types.

Integration/risk notes: producer fake allows “connected but never tracing” semantics so the SDK can keep running; consumer fake disconnects immediately so sessions fail fast. `CreateTraceWriter()` returns `nullptr`, so code assuming a backend-backed writer exists would break unless guarded upstream.

## `sources/perfetto/src/tracing/internal/tracing_muxer_fake.cc`
Purpose: always-failing muxer used before tracing initialization. Every API funnels to `FailUninitialized()` and aborts with a clear message.

Important symbols/config: `TracingMuxerFake::instance`, nested `FakePlatform::instance`, and overrides for datasource registration, writer creation, interceptor registration, trigger activation, and platform services. Dependencies are the real muxer base class and fatal logging.

Integration/risk notes: this avoids null checks in hot paths by providing a non-null object with fail-fast semantics. Any call into this file indicates initialization-order misuse rather than a recoverable runtime condition.

## `sources/perfetto/src/tracing/internal/tracing_muxer_fake.h`
Purpose: declaration of the fail-fast fake muxer and its fake platform. It exposes `TracingMuxerFake::Get()` as the singleton accessor used before initialization.

Important symbols/config: nested `FakePlatform`, overrides mirroring the real muxer surface, and `PERFETTO_NO_DESTROY` singleton storage. Dependencies are `TracingMuxer` and compiler annotations.

Study notes: this header shows the design choice clearly: uninitialized tracing state is represented by a concrete object, not `nullptr`. That keeps calling code simpler and pushes misuse detection into a centralized implementation.
