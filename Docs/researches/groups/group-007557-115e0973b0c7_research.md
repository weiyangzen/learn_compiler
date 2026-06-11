## `sources/perfetto/src/tracing/service/trace_buffer_v2_unittest.cc`
Purpose: exhaustive unit coverage for `TraceBufferV2`, especially ring-buffer overwrite/wrap behavior, packet fragmentation/reassembly, out-of-band patching, chunk recommit/rescrape flows, discard policy, cloning, and malicious/corrupt input handling. The fixture also enforces a postcondition that bytes beyond `used_size()` are zero-filled, which is a strong invariant for buffer accounting and snapshotting.

Important symbols/configuration:
- `TraceBufferV2Test` fixture wraps `TraceBufferV2::Create`, `FakeChunk` construction, `TryPatchChunkContents`, packet reads, and raw-buffer access.
- Flag aliases mirror `SharedMemoryABI::ChunkHeader` bits:
  - `kFirstPacketContinuesFromPrevChunk`
  - `kLastPacketContinuesOnNextChunk`
  - `kChunkNeedsPatching`
- Helper methods worth studying:
  - `ReadPacket(...)` converts `TracePacket::slices()` into `FakePacketFragment` vectors, exposing actual reader output.
  - `SuppressClientDchecksForTesting()` enables malformed/untrusted-input scenarios.
  - `AppendChunks(...)` quickly seeds ordered chunk sequences.
- Test families:
  - basic IO and exact-fit/padding/wrap cases
  - fragmentation and out-of-order chunk commit ordering
  - patch gating and patch application
  - malicious ABI inputs: zero-sized chunks, invalid varints, oversize chunks, OOB patches, override attacks
  - override/recommit semantics for incomplete and already-read chunks
  - `kDiscard` overwrite policy
  - `CloneReadOnly()` snapshot behavior
  - chunk-gap / previous-packet-dropped signalling
  - rescrape-after-eviction regressions
  - overwrite accounting regressions for already-consumed chunks

Dependencies:
- Core tracing types: `TraceBuffer`, `TraceBufferV2`, `TracePacket`, `SharedMemoryABI`, `ProducerID`, `WriterID`, `ChunkID`.
- Test scaffolding: `FakeChunk`, `FakePacketFragment`, gTest/gMock matchers.
- VM/page-mapping helpers: `src/base/test/vm_test_utils.h` for committed-memory assertions in clone tests.

Integration role:
- This file is effectively the executable spec for `TraceBufferV2` reader/writer semantics.
- It documents service-level expectations that `TracingServiceImpl` and producer commit paths rely on: ordering, gap detection, patch blocking, incomplete-chunk scraping, and clone correctness.
- Many tests encode subtle invariants around stats (`bytes_overwritten`, `chunks_rewritten`, `write_wrap_count`, `chunks_committed_out_of_order`, etc.), so they are also guarding telemetry/reporting correctness.

Risks:
- Very stateful behavior: several regressions target windows where payload is consumed but chunk cleanup has not yet converted it to padding; overwrite counters can easily miscount in these gaps.
- Chunk ID wraparound and out-of-order recommits are heavily exercised; any comparator or sequence-tracking change is high risk.
- Patching plus fragmentation is a major complexity hotspot: read blocking depends on `kChunkNeedsPatching` and `other_patches_pending`.
- Rescrape/recommit tests show that incomplete chunks can be reintroduced after eviction only under specific “strictly more payload” conditions; this logic is likely fragile.

Study notes:
- Read the tests by family, not linearly; each family maps to one internal mechanism.
- The override/rescrape tests near the end are especially valuable because they describe real historical failure modes in comments.
- The stats assertions are as important as payload assertions; they reveal intended accounting semantics, not just functional output.

## `sources/perfetto/src/tracing/service/tracing_service_endpoints_impl.cc`
Purpose: concrete implementation of tracing service endpoints for consumers, producers, and relay clients, bridging API-facing endpoint calls onto `TracingServiceImpl`, shared-memory commit flow, async task dispatch, observable-event delivery, and service-state/capability queries.

Important symbols/configuration:
- Local helper `EncodeCommitDataRequest(...)` packs producer ID, move/patch counts, and flush presence into an `int32_t` for metatracing.
- `ConsumerEndpointImpl`:
  - validates active session before operations like `StartTracing`, `DisableTracing`, `ReadBuffers`, `Flush`, `FreeBuffers`
  - batches `ObservableEvents` via `AddObservableEvents()` and posts them asynchronously
  - `QueryServiceState(...)` serializes producers, data sources, and tracing sessions into `TracingServiceState`
  - `QueryCapabilities(...)` advertises clone-session and observable-event support
  - `CloneSession(...)` delegates to `service_->FlushAndCloneSession`
- `ProducerEndpointImpl`:
  - tracks writer registrations in `writers_`
  - `CommitData(...)` is the main producer-to-service ingest path
  - supports two commit modes:
    - shared-memory acquisition via `TryAcquireChunkForReading`
    - inline IPC payload via `entry.data()`
  - extracts `writer_id`, `chunk_id`, packet count/flags from `SharedMemoryABI::ChunkHeader`
  - forwards payload to `service_->CopyProducerPageIntoLogBuffer(...)`
  - releases acquired SMB chunks with `ReleaseChunkAsFree(...)`
  - applies patches and flush acknowledgements after move processing
  - `SetupSharedMemory(...)` initializes `SharedMemoryABI` and optionally creates in-process `SharedMemoryArbiterImpl`
- `RelayEndpointImpl`:
  - caches serialized system info
  - keeps the last five clock-sync snapshots in `base::CircularQueue`

Dependencies:
- `TracingServiceImpl` is the central dependency for all endpoint actions.
- Uses Perfetto base/runtime utilities: `TaskRunner`, `WeakRunner`, `WeakPtrFactory`, file IO helpers, metatrace, version string helpers.
- Uses tracing-core API/interfaces: `Consumer`, `Producer`, `TraceWriter`, `TracingServiceCapabilities`, `TracingServiceState`, `SharedMemoryABI`.
- Android-only freeze detection depends on `/sys/fs/cgroup/.../cgroup.freeze` paths and `base::OpenFile`/`base::Read`.

Integration role:
- This is the service-side façade that IPC layers or in-process clients talk to.
- `ProducerEndpointImpl::CommitData` is the handoff point from producer-owned chunk state into trace-buffer ingestion and patch application.
- `ConsumerEndpointImpl` mediates async callbacks so service-thread operations do not directly reenter client code.
- The relay endpoint provides cross-machine metadata/clock synchronization for traced relay scenarios.

Risks:
- `CommitData(...)` handles untrusted producer input; malformed chunk sizes, bogus page indexes, and serialized inline chunk payloads are intentionally tolerated/skipped rather than trusted.
- Callback ordering is important: comment explicitly says `CommitDataCallback` must remain synchronous in-callstack.
- Consumer observable events are coalesced through a single pending `ObservableEvents`; reentrancy is handled carefully by moving the unique_ptr before callback.
- Android frozen-process detection is best-effort and path-sensitive; failures only log.
- `SetupSharedMemory(...)` assumes page size is KB-aligned and initializes both ABI and optional in-process arbiter consistently.

Study notes:
- `CommitData(...)` is the highest-value function to trace alongside `trace_buffer_v2_unittest.cc`; it shows how chunk metadata reaches the service buffer.
- The consumer methods are mostly thin guards/delegations, but `QueryServiceState(...)` exposes what state the service considers externally observable.
- Pay attention to comments about memory ordering around `TryAcquireChunkForReading()` and `ReleaseChunkAsFree()`; they define the ABI contract with producers.

## `sources/perfetto/src/tracing/service/tracing_service_endpoints_impl.h`
Purpose: declarations for the concrete producer, consumer, and relay endpoint implementations used by `TracingServiceImpl`. This header defines the state each endpoint retains and the service-facing helper methods beyond the public `TracingService::*Endpoint` interfaces.

Important symbols/configuration:
- `ProducerEndpointImpl` state:
  - identity and ownership: `id_`, `client_identity_`, `service_`, `producer_`
  - SMB state: `shared_memory_`, `shared_buffer_page_size_kb_`, `shmem_abi_`, producer-provided flag
  - producer metadata: `name_`, `machine_name_`, `sdk_version_`
  - mode flags: `in_process_`, `smb_scraping_enabled_`
  - authorization/tracking:
    - `allowed_target_buffers_`
    - `writers_` mapping `WriterID -> BufferID`
  - optional in-process arbiter: `inproc_shmem_arbiter_`
- Convenience/query methods:
  - `is_allowed_target_buffer(...)`
  - `buffer_id_for_writer(...)`
  - `IsShmemEmulated()`
  - `uid()`, `pid()`, `client_identity()`
- `ConsumerEndpointImpl` state:
  - `task_runner_`, `service_`, `consumer_`, `uid_`
  - `tracing_session_id_`
  - `observable_events_mask_`
  - pending `observable_events_`
  - weak-pointer factory for async callback safety
- `RelayEndpointImpl` state:
  - `relay_client_id_`
  - cached `serialized_system_info_`
  - bounded `synced_clocks_`
  - nested `SyncedClockSnapshots` struct storing sync mode and paired client/host clock vectors

Dependencies:
- Base utilities: circular queue, clock snapshots, thread checker, weak pointer/runner, scoped file.
- Tracing-core APIs: `ObservableEvents`, `SharedMemoryABI`, `TracingService`, forward declarations.
- Forward-declared internal types: `TracingServiceImpl`, `DataSourceInstance`, `TracingSession`, `TriggerInfo`, `SharedMemoryArbiterImpl`.

Integration role:
- This header defines the contract between `TracingServiceImpl` and its endpoint helpers.
- The extra non-interface methods (`SetupDataSource`, `OnFreeBuffers`, `OnDataSourceInstanceStateChange`, `NotifyCloneSnapshotTrigger`, etc.) show what service internals can drive on endpoints beyond direct client requests.
- Friend declarations indicate tight coupling: `TracingServiceImpl` and, in some cases, other endpoint classes reach private state directly.

Risks:
- `writers_` and `allowed_target_buffers_` are explicitly untrusted producer-originated metadata; callers must still validate buffer permissions before use.
- Lifetime is async-heavy: weak-pointer and weak-runner fields are essential because tasks may outlive endpoint destruction.
- The header exposes several mutable service-owned fields with friend access, increasing coupling and making invariants more distributed.

Study notes:
- Read this header as a map of long-lived endpoint state, then use the `.cc` file to see mutation sites.
- `smb_scraping_enabled_` is declared here but not exercised in the visible implementation body; it likely matters elsewhere in service logic, so avoid assuming semantics from this file alone.
- The comments on `allowed_target_buffers_` and `writers_` are important: they explain the security model for writer-to-buffer enforcement.
