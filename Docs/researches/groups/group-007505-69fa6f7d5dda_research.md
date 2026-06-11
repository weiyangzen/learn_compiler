## `sources/perfetto/src/trace_processor/importers/common/track_compressor_unittest.cc`
Purpose: behavioral tests for `TrackCompressor` interning semantics across begin/end, scoped slices, nesting, and cookie separation. Important fixtures build a minimal `TraceProcessorContext` with storage, trackers, and `TrackCompressor`; `kNestable` vs `kUnnestable` blueprints encode the main policy difference.
Integration: exercises `TrackTracker`-backed track creation through `TrackCompressor` and validates resulting `track_table` rows. Risks/study notes: good coverage for reuse rules and interleaving, but no assertions about bad dimension types, multiple processes with scoped overlap, or direct storage side effects beyond `upid`/name.

## `sources/perfetto/src/trace_processor/importers/common/track_tracker.cc`
Purpose: concrete track creation path for blueprint-based tracks. `AddTrack` materializes a `tables::TrackTable::Row`, maps well-known dimensions (`cpu`, `utid`, `upid`) into typed columns, interns dimension arg sets, and optionally emits description/custom args through `ArgsTracker`.
Dependencies: `TraceStorage`, `GlobalArgsTracker`, `CpuTracker`, `ArgsTracker`, and blueprint metadata from `tracks_internal.h`. Risks/study notes: dimension names are string-matched at runtime, so schema spelling is part of the ABI; only integer-typed `cpu/utid/upid` dimensions get promoted, everything else stays in arg sets.

## `sources/perfetto/src/trace_processor/importers/common/track_tracker.h`
Purpose: template-heavy public API for interning or force-creating tracks from compile-time blueprints. Core symbols are `InternTrack`, `CreateTrack`, `InternThreadTrack`, `InternTrackInner`, and `DimensionsToArgs`, with hashing-based interning via `tracks_`.
Integration: central bridge between blueprint declarations and `track_table` rows across the importer stack. Risks/study notes: `tracks_` keys only on `HashFromBlueprintAndDimensions`, not name/unit/args, so callers must not vary those for the same blueprint+dims; dynamic descriptions are explicitly unsupported despite public helper exposure; comments say 8 dimensions are supported, but the blueprint builders enforce `< 8`, i.e. at most 7.

## `sources/perfetto/src/trace_processor/importers/common/tracks.h`
Purpose: public blueprint-construction DSL for slice/counter tracks plus helper constructors for dimensions, names, units, and descriptions. Key APIs are `SliceBlueprint`, `CounterBlueprint`, `DimensionBlueprints`, `Dimensions`, and the `*Blueprint`/`Dynamic*` helper functions.
Integration: this is the user-facing layer consumed by importers and `TrackTracker` templates. Risks/study notes: compile-time ergonomics are strong, but many runtime invariants are only documented, not enforced here; the dimension-count static assertions currently contradict the “at most 8” comments.

## `sources/perfetto/src/trace_processor/importers/common/tracks_common.h`
Purpose: shared catalog of commonly reused dimension blueprints, units, and concrete slice/counter blueprints. Notable content includes memory-counter documentation URLs and rich `FnNameBlueprint`/`FnDescriptionBlueprint` lambdas for process memory tracks.
Integration: reduces duplicated schema definitions across importers and standardizes track naming/query shape. Risks/study notes: descriptions are part of user-visible semantics and include `PERFETTO_FATAL` for unknown memory keys; visible `kChromeProcessInstantBlueprint` uses `tracks::Dimensions(...)` where `DimensionBlueprints(...)` appears intended, which looks like a compile/configuration mismatch in this snapshot.

## `sources/perfetto/src/trace_processor/importers/common/tracks_internal.h`
Purpose: internal type system behind the blueprint API. Defines `BlueprintBase`, `BlueprintT`, dimension/name/unit/description blueprint variants, tuple aliases, and `HashFromBlueprintAndDimensions`.
Dependencies: `FnvHasher`, `StringPool::Id`, tuples/arrays. Risks/study notes: track interning identity includes blueprint type hash seed plus raw dimension values only; if two blueprints collide by type string and identical dimensions, higher-layer code must rely on distinct blueprint type strings.

## `sources/perfetto/src/trace_processor/importers/common/v8_profile_parser.cc`
Purpose: JSON parser for V8 CPU profile payloads using `json::SimpleJsonParser`. Main flow is `ParseV8Profile`/`ParseV8ProfileArgs`, decomposed into `ParseProfileFields`, `ParseCpuProfile`, `ParseNodes`, `ParseNode`, and `ParseCallFrame`.
Integration: converts trace-embedded JSON blobs into typed `V8Profile` structs for later ingestion. Risks/study notes: parser is intentionally partial and skips unknown fields, but it also tolerates missing required fields silently by leaving defaults/optionals unset.

## `sources/perfetto/src/trace_processor/importers/common/v8_profile_parser.h`
Purpose: typed representation of parsed V8 CPU profiles. `V8CallFrame`, `V8Node`, and `V8Profile` capture URLs, function names, parent/children links, samples, and time deltas.
Integration: header is data-model only, with two entry points for plain-profile JSON and trace-event-args JSON. Risks/study notes: structure is deliberately minimal; no validation helpers exist for node/sample consistency or required-field completeness.

## `sources/perfetto/src/trace_processor/importers/common/virtual_memory_mapping.cc`
Purpose: creates stack-profile mappings and interns frames/symbols against them. `CreateMapping` writes `stack_profile_mapping_table`; `InternFrame` routes through optional `JitCache`; `InternFrameImpl`/`CreateSymbol` populate frame and symbol tables.
Integration: common mapping abstraction shared by kernel/user/dummy mappings for symbolization and stack profiling. Risks/study notes: frame identity uses `(rel_pc, function_name)` within a mapping, so same PC with differing names produces multiple frames by design; symbol rows are emitted whenever source or line info exists.

## `sources/perfetto/src/trace_processor/importers/common/virtual_memory_mapping.h`
Purpose: abstract base and concrete subclasses for virtual-memory-backed mappings. Important APIs are address/rel_pc conversion, `InternFrame`, `FindFrameIds`, `CreateSymbol`, plus `KernelMemoryMapping`, `UserMemoryMapping`, and `DummyMemoryMapping`.
Integration: feeds stack-profile frame interning and online symbolization; `MappingTracker` and `JitCache` are declared friends. Risks/study notes: jitted mappings intentionally break stable `rel_pc -> FrameId` assumptions; dummy mappings provide fallback profiling when no real PC/mapping exists.

## `sources/perfetto/src/trace_processor/importers/etm/BUILD.gn`
Purpose: build definition for the ETM importer. It gates on `enable_perfetto_etm_importer`, splits public headers into `etm_header`, implementation into `etm`, and a focused unit-test source set.
Dependencies: OpenCSD (`../../../../gn:open_csd`), common/perf importers, storage/tables/types, and build-id utilities. Study note: ABI/tooling relevance is high because OpenCSD linkage and `tables_python` deps define generated-table availability for this importer.

## `sources/perfetto/src/trace_processor/importers/etm/element_cursor.cc`
Purpose: cursor-like wrapper over ETM chunk decoding that filters OpenCSD trace elements one-at-a-time. `Filter` initializes decoder state from chunk/session metadata; `Next` drives decode/flush cycles; `TraceElemIn` stops on the next matching element.
Integration: SQL-facing or analysis-facing iteration helper layered over `EtmV4Decoder`, `StorageHandle`, and `TargetMemoryReader`. Risks/study notes: `GetInstructionRange` only exposes backing bytes when the resolved `MappingVersion` fully contains the decoded range; this file assumes `TraceElemIn`/decoder sequencing is correct and uses `PERFETTO_CHECK` on mapping presence for instruction ranges.

## `sources/perfetto/src/trace_processor/importers/etm/element_cursor.h`
Purpose: declares the element cursor and a 64-bit `ElementTypeMask` filter. Important methods are `Filter`, `Next`, `Eof`, `element()`, `mapping()`, `has_instruction_range()`, and `GetInstructionRange()`.
Integration: implements `EtmV4Decoder::Delegate`, so it is the immediate consumer of decoded ETM elements. Risks/study notes: `ElementTypeMask::set_bit` uses `&=` instead of `|=`, which would clear bits rather than set them; several raw-pointer members are not initialized in the constructor in this snapshot, so safe usage depends on disciplined call order.

## `sources/perfetto/src/trace_processor/importers/etm/error_logger.cc`
Purpose: OpenCSD error-log adapter that records last global/per-channel errors and converts library return codes into `base::Status`. `ToErrorOrKeepGoing` is the key policy function mapping OpenCSD responses to either status failure or a “keep decoding?” bool.
Integration: shared by frame and packet decoders to normalize third-party error handling. Risks/study notes: messages below `OCSD_ERR_SEV_ERROR` are ignored; `setOutputLogger` hard-fails, so external log redirection is intentionally unsupported.

## `sources/perfetto/src/trace_processor/importers/etm/error_logger.h`
Purpose: interface declaration for the OpenCSD error adapter. Exposes OpenCSD callback overrides plus convenience wrappers `ToStatus` and `ToErrorOrKeepGoing`.
Integration: embedded inside `EtmV4Decoder` and `FrameDecoder`. Risks/study notes: header declares a private `ToError(ocsd_datapath_resp_t)` overload that is not defined in the visible `.cc`; current callers do not appear to need it, so it reads as dead/incomplete API surface.

## `sources/perfetto/src/trace_processor/importers/etm/etm_tracker.cc`
Purpose: persists ETM sessions, chunks, and per-CPU configuration rows into trace storage. `AddSessionData` writes chunk rows and blob payloads; `InsertEtmV4Config` translates OpenCSD config objects into table rows plus stored config payloads; `Finalize` initializes `TargetMemory`.
Integration: storage-owning coordinator for the ETM importer pipeline. Risks/study notes: `row.max_speculation_depth` is assigned twice; config/chunk set IDs are derived from current row counts, so ordering assumptions matter.

## `sources/perfetto/src/trace_processor/importers/etm/etm_tracker.h`
Purpose: small `Destructible` service object for ETM storage population. Public surface is `Finalize`, `AddSessionData`, and `InsertEtmV4Config`; `PerCpuConfiguration` is a `FlatHashMap<uint32_t, unique_ptr<Configuration>>`.
Integration: used by the ETM aux-data demultiplexer during initialization and finalization. Study note: this is a thin persistence layer, not a decoder.

## `sources/perfetto/src/trace_processor/importers/etm/etm_v4_decoder.cc`
Purpose: wraps OpenCSD packet processing into a simpler decode API with status handling and mapping lookup enrichment. `Init` wires logger, protocol config, instruction decode, memory access, and element callbacks; `TraceElemIn` decorates certain element kinds with `MappingVersion` context before forwarding to the delegate.
Integration: core ETM raw-stream decoder used by `ElementCursor`. Risks/study notes: instruction ranges that cross mapping boundaries only log an error and continue; size arguments are clamped to `uint32_t` because OpenCSD uses 32-bit lengths.

## `sources/perfetto/src/trace_processor/importers/etm/etm_v4_decoder.h`
Purpose: declares the ETM decoder wrapper and its delegate callback contract. Public operations are `Create`, `Reset`, `Data`, `Flush`, and `Eot`.
Integration: isolates OpenCSD object graph and error handling from higher ETM code. Study note: delegate receives both raw `OcsdTraceElement` and resolved `MappingVersion*`, so downstream code does not need to repeat mapping lookups.

## `sources/perfetto/src/trace_processor/importers/etm/etm_v4_stream.cc`
Purpose: per-CPU AUX stream handler for ETM v4 data. It distinguishes raw TRBE-style data from framed ETR-style data, buffers framed fragments via `FrameDecoder`, groups chunks into sessions, and optionally emits an `etm_session` counter track at session start.
Integration: sits between perf AUX parsing and ETM chunk persistence. Risks/study notes: raw-data handling assumes a session already exists and `AddChunk` checks that; framed mode resets the frame decoder for every AUX record and treats data loss by index advancement only.

## `sources/perfetto/src/trace_processor/importers/etm/etm_v4_stream.h`
Purpose: declaration of the per-CPU ETM stream, implementing both perf’s `AuxDataStream` and OpenCSD’s `ITrcDataIn`. Key state is current session, stream activity, logical byte index, and temporary framed-data buffer.
Integration: attached to per-trace-stream IDs by the demultiplexer. Study note: comments document an important behavioral split between raw and framed ETM data formats.

## `sources/perfetto/src/trace_processor/importers/etm/etm_v4_stream_demultiplexer.cc`
Purpose: ETM AUX tokenizer/demultiplexer for perf imports. It parses `AUXTRACE_INFO` into per-CPU `Configuration`s, validates trace IDs/context-ID support, initializes `EtmTracker`, creates one `EtmV4Stream` per CPU, and attaches them to a shared `FrameDecoder`.
Integration: entry point that adapts perf AUX infrastructure to ETM-specific streams. Risks/study notes: duplicate CPU IDs or trace IDs are hard errors; only CPU-bound AUX streams are supported; ETR framed data and TRBE raw data are both documented explicitly here.

## `sources/perfetto/src/trace_processor/importers/etm/etm_v4_stream_demultiplexer.h`
Purpose: minimal factory declaration exposing `CreateEtmV4StreamDemultiplexer`. Integration role is to hide the internal concrete tokenizer class behind the perf importer interface.
Study note: all implementation and validation logic lives in the `.cc`; the header is intentionally narrow.

## `sources/perfetto/src/trace_processor/importers/etm/frame_decoder.cc`
Purpose: thin wrapper around OpenCSD frame deformatter. `Init` attaches error logging and selects `OCSD_DFRMTR_FRAME_MEM_ALIGN`; `TraceDataIn` and `Attach` forward operations with status conversion.
Integration: shared decoder used to split framed ETR data into per-trace-stream payloads before handing them to `EtmV4Stream`. Study note: demux stats are retained internally via `demux_stats_`, but no visible reporting API is exposed here.

## `sources/perfetto/src/trace_processor/importers/etm/frame_decoder.h`
Purpose: declaration of the frame deformatter wrapper. Exposes `Init`, `TraceDataIn`, and `Attach`.
Integration: owned by the ETM stream demultiplexer. Risks/study notes: the API surface is deliberately minimal, so any richer frame-level stats or controls would need extension here.

## `sources/perfetto/src/trace_processor/importers/etm/mapping_version.cc`
Purpose: immutable-ish time/versioned mapping segment with optional content blob. The constructor enforces blob-size/range-length consistency, and `SplitFront` partitions one mapping into head/tail versions while slicing content accordingly.
Integration: foundational data structure for slab decomposition in `VirtualAddressSpace`. Study note: content copying during splits is explicit and potentially expensive but keeps later lookups simple.

## `sources/perfetto/src/trace_processor/importers/etm/mapping_version.h`
Purpose: value type representing a mapping interval at a creation timestamp, plus optional raw bytes. Important methods are `Contains`, `data`, and `SplitFront`.
Integration: used by target-memory lookup, ETM instruction extraction, and address-space indexing. Study note: empty `TraceBlob` means “mapping known, bytes unavailable”.

## `sources/perfetto/src/trace_processor/importers/etm/opencsd.h`
Purpose: controlled include shim for OpenCSD. It re-exports only the interfaces/types actually needed and intentionally avoids broader headers that bring in problematic inline exception-throwing code on GCC.
Integration: defines the binary/tooling boundary to the external OpenCSD library. Study note: this file is effectively part of build hygiene and portability strategy.

## `sources/perfetto/src/trace_processor/importers/etm/sql_values.h`
Purpose: SQL-facing wrapper for decoded instruction-range data. `InstructionRangeSqlValue` carries config ID, ISA, start address, and raw instruction-byte pointers.
Integration: returned by `ElementCursor::GetInstructionRange` for query/extraction paths. Risks/study notes: pointers are only valid while the underlying chunk/mapping storage remains alive.

## `sources/perfetto/src/trace_processor/importers/etm/storage_handle.cc`
Purpose: storage-side helper for ETM opaque payload vectors. It stores/retrieves `Configuration` objects and `TraceBlobView` chunks with row-index consistency checks against generated table IDs.
Integration: bridges generated ETM tables and parallel in-memory payload arrays kept in `TraceStorage`. Study note: ID-to-vector-position equality is an invariant enforced by `PERFETTO_CHECK`.

## `sources/perfetto/src/trace_processor/importers/etm/storage_handle.h`
Purpose: declaration of the ETM payload helper and config-table flag enum. Important flags are `HAS_CYCLE_COUNT` and `TS_ENABLED`.
Integration: used throughout ETM code wherever generated rows need associated opaque config/blob payloads. Study note: the helper can be constructed from either full context or raw storage.

## `sources/perfetto/src/trace_processor/importers/etm/target_memory.cc`
Purpose: builds a point-in-time memory model from recorded `mmap` data for kernel and per-process spaces. The constructor partitions mappings by `upid`, builds `VirtualAddressSpace` instances, and caches `tid -> upid -> address space` lookups.
Integration: backing store for live instruction-byte access during ETM decoding. Risks/study notes: target memory is built at finalize time from existing storage tables, so ETM decode paths depend on mmap/profile data already being present and consistent.

## `sources/perfetto/src/trace_processor/importers/etm/target_memory.h`
Purpose: query interface for “which mapping covered this thread/address/range at time T?”. Key methods are `FindMapping`, `IsKernelAddress`, and static storage bootstrap/accessors.
Integration: consumed by `TargetMemoryReader` and ultimately OpenCSD memory callbacks. Study note: kernel space is treated as globally shared; user lookups are thread-scoped via `tid`.

## `sources/perfetto/src/trace_processor/importers/etm/target_memory_reader.cc`
Purpose: OpenCSD `ITargetMemAccess` adapter that serves instruction bytes out of `TargetMemory`. It tracks current thread context and timestamp, caches the last mapping, and can expose the current mapping for decoded addresses.
Integration: attached directly to `EtmV4Decoder`. Risks/study notes: read requests outside `OCSD_MEM_SPACE_EL1N` return zero bytes; correctness depends on prior `SetPeContext` and `SetTs` calls, since address resolution is thread/time sensitive.

## `sources/perfetto/src/trace_processor/importers/etm/target_memory_reader.h`
Purpose: declaration of the target-memory callback adapter. Public surface is `ReadTargetMemory`, cache invalidation, `SetTs`, `SetPeContext`, and `FindMapping`.
Integration: OpenCSD-facing memory service. Risks/study notes: this snapshot shows duplicated `address_range.h` includes and uninitialized `ts_`/`cached_mapping_` members, which is a real UB risk unless callers always initialize state before any read.

## `sources/perfetto/src/trace_processor/importers/etm/types.cc`
Purpose: out-of-line destructor definition for `Configuration`. Integration role is mainly to keep the `std::variant`/OpenCSD wrapper type linkable with a virtual base.
Study note: no logic beyond ownership cleanup.

## `sources/perfetto/src/trace_processor/importers/etm/types.h`
Purpose: `Configuration` wrapper that stores either `EtmV4Config` or `ETEConfig` in a `std::variant` while exposing a common `etm_v4_config()` view. This makes OpenCSD config objects storable as `Destructible` trace-storage payloads.
Integration: used by auxtrace-info parsing, ETM storage, and decoder initialization. Study note: the accessor relies on both variant alternatives being usable as `EtmV4Config` references.

## `sources/perfetto/src/trace_processor/importers/etm/util.cc`
Purpose: string conversion helpers for OpenCSD enums plus reverse lookup for generic element types. The `ToString(ocsd_gen_trc_elem_t)` switch also statically checks compatibility with `ElementTypeMask`.
Integration: used when persisting or querying ETM metadata in readable form. Risks/study notes: reverse mapping exists only for element types, not ISA/profile/etc.; unsupported enum values hard-fail via `PERFETTO_CHECK(false)`.

## `sources/perfetto/src/trace_processor/importers/etm/util.h`
Purpose: declaration of OpenCSD enum-to-string helpers and `FromString` for element types. Integration is utility-only, shared across ETM importer components.
Study note: only the APIs visible in `.cc` are declared; no generic formatting layer exists.

## `sources/perfetto/src/trace_processor/importers/etm/virtual_address_space.cc`
Purpose: constructs and queries slab-decomposed address-space timelines. `Builder::AddMapping` loads content from registered files when available, `Build` splits mappings on all address vertices into non-overlapping slabs, and `FindMapping` performs a single `lower_bound` by address/time.
Integration: core data structure that makes ETM mapping resolution fast enough for decode-time use. Risks/study notes: file-content loading requires the requested file range to exist and currently copies bytes; slab decomposition can grow with overlap complexity, though comments argue overlaps should be rare.

## `sources/perfetto/src/trace_processor/importers/etm/virtual_address_space.h`
Purpose: API and algorithm documentation for address/time point-location over mappings. The key design is one vector of `MappingVersion` slabs ordered by ascending address and descending creation time, plus a builder using a stricter `std::set` ordering.
Integration: central lookup primitive for `TargetMemory`. Study note: comments are unusually valuable here because they explain the geometric model and why `lower_bound` works.

## `sources/perfetto/src/trace_processor/importers/etm/virtual_address_space_unittest.cc`
Purpose: targeted tests for slab lookup semantics in empty, disjoint, and overlapping mapping layouts. Helpers synthesize `stack_profile_mapping_table` and `mmap_record_table` rows, then assert returned `MappingVersion::id()`.
Integration: validates the address/time resolution contract independent of ETM decode. Risks/study notes: tests cover core overlap precedence well, but do not exercise file-backed content copying or equal-timestamp/equal-address collision cases.

## `sources/perfetto/src/trace_processor/importers/etw/BUILD.gn`
Purpose: build split for ETW importer. `minimal` contains tracker/module scaffolding; `full` adds tokenizer/parser/module implementation and depends on sorter, syscall/i2c importers, and proto packet-sequence state generation.
Integration: separates a lighter ETW surface from the full parser pipeline. Study note: protobuf zero-copy targets under `protos/perfetto/trace/etw` are a key schema dependency.

## `sources/perfetto/src/trace_processor/importers/etw/disk_io_tracker.cc`
Purpose: ETW disk-I/O event parser that emits scoped slices per thread. It decodes `DiskIoEtwEvent`, maps opcodes to human-readable names, builds a per-event args callback, interns a compressed per-thread track via `TrackCompressor`, and calls `slice_tracker->Scoped`.
Integration: invoked from `EtwParser` for `decoder.disk_io()`. Risks/study notes: unknown opcodes increment `stats::missing_disk_io_event_name`; duration comes from ETW `response_time` and defaults to zero, so absent timing data degrades into instant/scoped slices.

## `sources/perfetto/src/trace_processor/importers/etw/disk_io_tracker.h`
Purpose: declaration of the ETW disk-I/O tracker and its pre-interned argument-name strings. Public API is a single `ParseDiskIo`.
Integration: lightweight helper owned by `EtwParser`. Study note: constructor-side string interning is the only visible optimization, but it matters because these parsers run per event.

## `sources/perfetto/src/trace_processor/importers/etw/etw_module.cc`
Purpose: base ETW importer module stub layered on `ProtoImporterModule`. The default `ParseEtwEventData` is a no-op.
Integration: provides a common type for ETW module variants. Study note: actual functionality is supplied by `EtwModuleImpl`, so this file is mostly scaffolding.

## `sources/perfetto/src/trace_processor/importers/etw/etw_module.h`
Purpose: declaration of the ETW proto importer module base class. It exposes `ParseEtwEventData` as a virtual extension point for downstream implementations.
Integration: used by the fuller ETW module implementation to plug into proto import. Study note: method is virtual but not pure, enabling the minimal no-op base.

## `sources/perfetto/src/trace_processor/importers/etw/etw_module_impl.cc`
Purpose: concrete ETW proto importer module that registers for `TracePacket::etw_events` and hands bundle payloads to `EtwTokenizer`. `TokenizePacket` slices the packet field and marks the field handled.
Integration: top-level ETW entry point inside trace packet tokenization. Risks/study notes: only one field is handled here; everything else is ignored by design.

## `sources/perfetto/src/trace_processor/importers/etw/etw_module_impl.h`
Purpose: declaration of the full ETW module implementation, bundling `EtwTokenizer` and `EtwParser`. Its override of `ParseEtwEventData` runs the parser and logs parser errors.
Integration: connects tokenization-time ETW event extraction to parse-time ingestion. Study note: parse failures are logged, not escalated, so malformed ETW events are non-fatal at this layer.

## `sources/perfetto/src/trace_processor/importers/etw/etw_parser.cc`
Purpose: main ETW event parser for scheduling, ready-thread, meminfo, file I/O, and disk I/O events. It decodes `EtwTraceEvent`, normalizes anonymized thread IDs, updates thread/process state, emits counters via `TrackTracker`/`EventTracker`, and delegates file/disk subparsing.
Integration: central ETW semantic ingestion stage after tokenization. Risks/study notes: `ParseMemInfo` interns many counter tracks dynamically, including per-priority standby/repurposed names; scheduling logic tracks pending slices per CPU and increments stats on invalid/mismatched task-state data.

## `sources/perfetto/src/trace_processor/importers/etw/etw_parser.h`
Purpose: declaration of the ETW parser plus its helper methods for specific event kinds and task/wait state mapping. State includes `SchedEventState`, an anonymized-process string ID, and a `DiskIoTracker`.
Integration: used solely by `EtwModuleImpl` in the visible code. Study note: `FileIoTracker` is not stored as a member here because it is accessed through `TraceProcessorContext`.

## `sources/perfetto/src/trace_processor/importers/etw/etw_tokenizer.cc`
Purpose: ETW bundle/event tokenizer that extracts per-event CPU and timestamp, validates CPU bounds, and forwards raw event slices to the module context as `TracePacketData`. `TokenizeEtwBundle` iterates bundle events; `TokenizeEtwEvent` handles fallback CPU inheritance from the bundle.
Integration: first ETW-specific stage after raw packet field extraction. Risks/study notes: timestamps are just cast to `int64_t` here, with no visible clock conversion; missing CPU or timestamp is treated as parse failure.

## `sources/perfetto/src/trace_processor/importers/etw/etw_tokenizer.h`
Purpose: declaration of the ETW tokenizer with one public bundle-entry method and a private per-event helper. Integration is narrow: it pushes ETW events into `ProtoImporterModuleContext`.
Study note: this layer preserves the original event blob for the parser rather than decoding fields eagerly.

## `sources/perfetto/src/trace_processor/importers/etw/file_io_tracker.cc`
Purpose: large ETW file-I/O tracker that reconstructs per-thread file operation slices, keyed primarily by IRP. It pre-interns event names and file-info-class names, parses many ETW file I/O message variants into arg callbacks, starts/ends slices via `TrackCompressor`, and records zero-duration fallback slices for missing IRPs or unmatched start/end pairs.
Integration: called by `EtwParser` for all visible ETW file I/O payload variants. Risks/study notes: correctness depends on IRP reuse/end matching; unmatched starts are force-closed when an IRP is reused, unmatched ends are recorded as synthetic zero-duration `EndOperation` slices, and all orphaned starts must be drained via `OnEventsFullyExtracted()` to avoid state leakage.
