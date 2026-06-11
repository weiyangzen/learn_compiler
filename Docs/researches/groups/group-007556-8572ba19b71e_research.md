## `sources/perfetto/src/tracing/service/trace_buffer_v1_unittest.cc`
Purpose: exhaustive behavioral test suite for `TraceBufferV1`, covering ring-buffer overwrite/discard semantics, fragmented packet reassembly, out-of-band patching, malicious/corrupt producer inputs, chunk re-commit behavior, sequence iteration, and read-only cloning.

Important symbols/configuration:
- `TraceBufferTest` fixture exposes internals via `static_cast<TraceBufferV1*>`, `GetReadIterForSequence`, `GetIndex`, and `SuppressClientDchecksForTesting()`.
- Constants mirror `SharedMemoryABI::ChunkHeader` flags: continuation flags and `kChunkNeedsPatching`.
- Helper methods (`CreateChunk`, `ReadPacket`, `AppendChunks`, `IteratorSeqEq`) use `FakeChunk`/`FakePacketFragment` to encode expected fragment layouts.
- Clone tests are gated by `PERFETTO_FLAGS(BUFFER_CLONE_PRESERVE_READ_ITER)`, so clone semantics are intentionally feature-flagged and transitional.

Dependencies:
- Core API: `TraceBuffer`, `TraceBufferV1`, `TracePacket`, `SharedMemoryABI`, `ClientIdentity`.
- Test-only helpers: `FakeChunk`, `FakePacketFragment`, `vm_test_utils::IsMapped`, gTest/gMock matchers.

Integration role:
- Acts as executable spec for legacy V1 behavior, especially around packet ordering, overwrite accounting, incomplete chunks, patch unblock behavior, and malicious-input resilience.
- Several tests define compatibility expectations likely relevant to `TraceBufferV2` and the V1/V2 shadow comparator.

Risks:
- Many tests reach through V1 internals (`index_`, raw buffer bytes, `data_`, private toggles), so implementation refactors can break tests even if public behavior is unchanged.
- The suite encodes subtle semantics: empty packets skipped, fragmented packets stalled on missing continuation or pending patches, incomplete-chunk recommit rules, and clone-read cursor preservation toggled by a flag.
- Malicious-input tests imply parser hardening is security-relevant: zero varints, overlong varints, oversized chunks, invalid patch offsets, and duplicate/reordered chunk IDs must not wedge the reader.

Study notes:
- Read this file as the best visible behavioral contract for chunk lifecycle and readback semantics.
- The most informative clusters are: `Fragments_*`, `Patching_*`, `Malicious_*`, `Override_*`, and `Clone_*`.
- Stats fields matter operationally: chunks/bytes written-read-overwritten, padding written/cleared, ABI violations, out-of-order commits, rewrite counts, and per-sequence dropped-packet signaling.

## `sources/perfetto/src/tracing/service/trace_buffer_v1_with_v2_shadow.cc`
Purpose: temporary comparison wrapper that mirrors all writes into both `TraceBufferV1` and `TraceBufferV2`, returns V1 read results, and records packet-level agreement stats to validate V2 rollout.

Important symbols/configuration:
- `kMaxPacketHashes = 1000000` bounds comparison memory; after that, V2 hashing stops and stats become incomplete by design.
- `ComputePacketHash()` hashes packet slice bytes plus trusted `producer_id` and `writer_id`; `ClientIdentity`/UID are not part of the comparison key.
- `IncrementWithSaturation()` stores per-hash counts in `uint16_t`, preventing overflow but capping multiplicity accuracy.
- `TryPatchChunkContents()` returns V1’s result while separately counting V1/V2 patch success.

Dependencies:
- Concrete buffers: `TraceBufferV1`, `TraceBufferV2`.
- Hashing: `base::MurmurHashCombiner`, `FlatHashMap`.
- Packet API: `TracePacket`, `TraceBuffer::PacketSequenceProperties`.

Integration role:
- Shadow mode lets production or test traffic exercise V2 without changing externally visible readback behavior.
- `BeginRead()` eagerly drains V2 into hash counts, then `ReadNextTracePacket()` incrementally records V1 hashes; `stats()` augments V1 stats with shadow comparison fields.

Risks:
- Comparison is multiset-based by hash, not a strict sequence diff; ordering mismatches can be hidden if packet multisets match.
- Hash collisions are possible, though likely rare; they would underreport divergence.
- V2 is fully drained at `BeginRead()`, so shadow cost is front-loaded and potentially high for large buffers.
- Returning V1’s patch result means caller-visible behavior may differ from V2 internal success/failure until shadow stats are inspected.

Study notes:
- This file is rollout instrumentation, not a new buffer algorithm.
- The most important contract is that shadow stats are derived lazily in `stats()` from accumulated packet-hash counts and patch counters.
- Clone intentionally preserves patch counters but resets comparison state, so cloned snapshots are fresh observers, not continuity-preserving diff sessions.

## `sources/perfetto/src/tracing/service/trace_buffer_v1_with_v2_shadow.h`
Purpose: public declaration of the temporary dual-buffer shadow wrapper used to compare `TraceBufferV2` against legacy `TraceBufferV1`.

Important symbols/configuration:
- `TraceBufferV1WithV2Shadow : public TraceBuffer` exposes normal buffer APIs while delegating reads to V1 and shadowing writes to both implementations.
- `buf_type()` returns `kV1WithV2Shadow`, so callers can distinguish this mode.
- `packet_hashes_` is an append-only `FlatHashMap<uint64_t, HashPacketCounts>` keyed by precomputed packet hash.
- Patch stats are tracked separately: `patches_attempted_`, `v1_patches_succeeded_`, `v2_patches_succeeded_`.

Dependencies:
- Base buffer abstraction: `src/tracing/service/trace_buffer.h`.
- Perfetto hash map utilities.
- Forward declaration of `TracePacket`; concrete V1/V2 types remain hidden in the implementation.

Integration role:
- Documents the shadow algorithm explicitly: write/patch both, eagerly read/hash V2 on `BeginRead`, hash V1 as caller drains packets, and surface comparison data via `stats()`.
- Keeps compatibility at the `TraceBuffer` interface level, making it swappable wherever a buffer implementation is chosen.

Risks:
- Header comments explicitly mark it temporary; downstream code should avoid depending on long-term API stability.
- `kSeenInV1` and `kSeenInV2` constants are declared but unused in the visible implementation, suggesting earlier bitset logic or future cleanup.
- `mutable TraceStats::BufferStats stats_` means `stats()` has side effects on cached state despite being `const`.

Study notes:
- This header is mainly architecture documentation for the shadow-mode experiment.
- Key design choice: comparison is observational only; externally returned data is always V1.
- Memory overhead is inherently near 2x buffer storage plus hash bookkeeping.

## `sources/perfetto/src/tracing/service/trace_buffer_v2.cc`
Purpose: implementation of the new trace buffer engine. It stores producer chunks as `TBChunk`s in paged memory, preserves per-sequence FIFO semantics across out-of-order commits, supports fragmented-packet reassembly, patching, overwrite/discard policies, incomplete-chunk recommit, clone snapshots, and optional ProtoVM processing of overwritten packets.

Important symbols/configuration:
- Local flag aliases mirror ABI chunk flags and add internal `kChunkIncomplete`.
- `ChunkIdCompare()` defines modular ordering in wrapping 32-bit `ChunkID` space.
- GC tuning: `kKeepLastEmptySeq = 1024`, `kEmptySequencesGcTreshold = 1152`.
- `SequenceState` tracks ordered chunk offsets, data-loss state, generation-based skip suppression, and `last_chunk_consumed` metadata used for gap detection and incomplete-chunk re-admission.
- `FragIterator` parses varint-sized fragments defensively and detects corruption or `SharedMemoryABI::kPacketSizeDropPacket`.
- `ChunkSeqIterator` walks one logical sequence by chunk ID order, independent of physical ring position.
- `ChunkSeqReader` is the core read/erase engine; it consumes packets in sequence order up to a target chunk, optionally reassembling fragmented packets across later chunks.
- `CopyChunkUntrusted()` is the central mutator: validates fragments, handles incomplete chunks, recommits, wrap/padding, overwrite/delete, out-of-order insertion, and stats.
- `DeleteNextChunksFor()` is the overwrite path; it consumes affected packets first, marks sequence data loss, optionally feeds ProtoVMs, then leaves padding.
- `CloneReadOnly()` copies paged memory and sequence metadata, resets read counters, and clones ProtoVM instances.

Dependencies:
- Perfetto core/base: logging, paged memory, string/hash utilities, `TracePacket`, `Slice`, `TraceStats`, `SharedMemoryABI`, `ClientIdentity`.
- Internal data structures: `CircularQueue`, `FlatHashMap`, `FlatSet`, `SmallVector`.
- Packet decoding: `protozero::proto_utils::ParseVarInt`.
- Optional overwrite-time processing: `src/protovm/vm.h`.

Integration role:
- This is the replacement candidate for V1; it exposes the standard `TraceBuffer` interface and is designed to match visible semantics while simplifying/modernizing internal representation.
- It also adds capabilities not evident in V1 here, notably ProtoVM hookup during overwrite eviction.
- The implementation preserves global FIFO approximately by scanning buffer order while replaying per-sequence order through `ChunkSeqReader`.

Risks:
- Correctness depends on several interacting invariants: `SequenceState.chunks` sorted by modular `ChunkID`, `payload_avail` monotonically shrinking, only first-sequence-chunk erase in `ChunkSeqIterator`, and read/write phases not overlapping.
- Recommit and incomplete-chunk re-admission are subtle; mis-handling can duplicate or skip fragments.
- `TryPatchChunkContents()` does a reverse linear scan of a sequence’s chunk list, which is acceptable for common recent-patch cases but not asymptotically ideal.
- Shadowed or malicious inputs rely on `suppress_client_dchecks_for_testing_`; production hardening is partly CHECK-based and partly stats-based.
- Hash/checksum validation is only basic chunk integrity, not cryptographic protection.
- GC of empty sequences trades memory for long-tail dropped-packet detection; very sparse writers older than the retention window lose continuity state.
- Clone semantics reset read stats and readback state but preserve sequence metadata and discard state, so snapshot behavior is intentionally not a byte-for-byte logical replay of prior reads.

Study notes:
- The control-flow backbone is `BeginRead()` -> `ReadNextTracePacket()` -> `ChunkSeqReader::ReadNextPacketInSeqOrder()`.
- For write-path understanding, study `CopyChunkUntrusted()` together with `DeleteNextChunksFor()`.
- Fragment handling semantics are encoded in `FragIterator` plus `ReassembleFragmentedPacket()`: incomplete/missing/patch-pending sequences stall rather than emit partial packets.
- ProtoVM integration is overwrite-only: overwritten packets are materialized into contiguous bytes and offered as patches to matching VMs.

## `sources/perfetto/src/tracing/service/trace_buffer_v2.h`
Purpose: declaration and in-file design guide for `TraceBufferV2` and its internal chunk/sequence/fragment reader machinery.

Important symbols/configuration:
- `internal::TBChunk` is the on-buffer storage format: 16-byte header, aligned to 16 bytes, storing `chunk_id`, merged producer/writer key, nominal size, valid payload size, unread payload count, flags, and a debug checksum.
- `TBChunk::OuterSize()` defines allocation/padding layout and is foundational to wrap/overwrite behavior.
- `SequenceState` holds per-sequence ordering and loss-tracking state; `last_chunk_consumed` is specifically for gap detection and recommit policy.
- `Frag` encodes one parsed packet fragment with explicit type (`Whole`, `Begin`, `Continue`, `End`).
- `FragIterator`, `ChunkSeqIterator`, and `ChunkSeqReader` separate tokenization, sequence traversal, and high-level packet consumption responsibilities.
- `TraceBufferV2::Vm` models ProtoVM attachment keyed by data source name + program hash with a producer ID set.
- `buf_type()` returns `kV2`.

Dependencies:
- Public tracing types: `TracePacket`, `Slice`, `TraceStats`, `ClientIdentity`, `basic_types`.
- Base/runtime utilities: paged memory, queues, hash maps, flat sets, thread annotations, logging.
- Service-side helpers: `Histogram`, `TraceBuffer`.

Integration role:
- The header is both API contract and implementation map; comments explain ordering guarantees, incomplete-chunk semantics, overwrite behavior, and clone expectations.
- Internal classes are nested under `internal` but still tightly coupled through friendship, reflecting an implementation intended for local compilation-unit cohesion rather than broad reuse.

Risks:
- Comments reveal a number of intentionally nontrivial semantics: reads are destructive, sequence FIFO is guaranteed only within `{ProducerID, WriterID}`, clone resets read iterators, and incomplete chunks block progress until recommit.
- `TBChunk` layout compatibility with shared-memory chunk patch offsets is important even though the struct itself is not ABI-stable.
- Some implementation assumptions are explicit and fragile, such as stable `SequenceState*` pointers from `unordered_map` usage patterns and chunk alignment/padding rules.

Study notes:
- This header is the best quick orientation for V2 architecture before reading the `.cc`.
- The most important abstractions to memorize are: ring buffer stores `TBChunk`s by physical order, `SequenceState.chunks` stores logical order, and `ChunkSeqReader` bridges the two during reads/overwrites.
- ProtoVM support is integrated at buffer level, not as a separate eviction observer.
