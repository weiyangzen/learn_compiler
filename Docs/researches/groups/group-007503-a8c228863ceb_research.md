## `sources/perfetto/src/trace_processor/importers/art_method/art_method_v2_tokenizer.h`
Purpose: declares a `ChunkedTraceReader` implementation for ART method v2 traces, with explicit staged parsing hooks (`Parse`, `OnPushDataToSorter`, `OnEventsFullyExtracted`).

Important symbols/configuration:
- `ArtMethodV2Tokenizer` owns a `TraceSorter::Stream<ArtMethodEvent>` and a `util::TraceBlobViewReader`.
- `MethodInfo` stores interned method metadata: `name`, optional `pathname`, optional `line_number`.
- `ThreadInfo` tracks per-thread `comm`, whether it has been consumed, and a `method_stack`.
- Parse state flags: `header_parsed_`, `is_dual_clock_`, `trace_complete_`, `is_parsing_summary_`, plus timing fields `ts_`, `start_tsc_`, `tsc_frequency_`.

Dependencies/integration:
- Feeds `ArtMethodEvent` into the sorter, so this is tokenizer-stage logic rather than direct table writes.
- Uses `TraceProcessorContext`, `TraceStorage`, and string interning via `StringId`.
- `thread_map_`/`method_map_` indicate deferred resolution of thread/method metadata while parsing the stream.

Risks/study notes:
- Header/summary/body parsing is stateful and likely sensitive to chunk boundaries.
- Dual-clock support and TSC frequency fields imply timestamp normalization complexity.
- `method_stack` suggests enter/exit reconstruction; malformed nesting is an obvious correctness risk.

## `sources/perfetto/src/trace_processor/importers/collapsed_stack/BUILD.gn`
Purpose: defines the `collapsed_stack` source set for a text importer of Brendan Gregg-style collapsed stacks.

Important symbols/configuration:
- Sources are only `collapsed_stack_trace_reader.cc/.h`.
- Depends on common importer infrastructure, storage/types, generated profiler tables, and `trace_blob_view_reader`.

Dependencies/integration:
- `../../tables:tables_python` and `../../storage` show this importer writes directly into Perfetto tables rather than sorter events.
- `../../importers/common` provides the `ChunkedTraceReader` base and mapping/stack profile helpers used by the implementation.

Risks/study notes:
- Minimal target boundary; almost all semantics live in the reader implementation.
- Build dependency on profiler tables signals this importer contributes aggregate profile/sample data, not generic slices/counters.

## `sources/perfetto/src/trace_processor/importers/collapsed_stack/collapsed_stack_trace_reader.cc`
Purpose: parses newline-delimited collapsed stack samples and converts them into aggregate profile/sample rows.

Important symbols/configuration:
- `Parse` buffers arbitrary chunks in `reader_`, splits on `\n`, and parses complete lines only.
- `OnPushDataToSorter` flushes a final unterminated line.
- `ParseLine` trims whitespace, ignores blank/comment lines, splits `"frame1;frame2 ... count"` into stack and count, interns frames, builds a callsite chain, then inserts an aggregate sample.

Dependencies/integration:
- Lazily creates one aggregate profile row via `mutable_aggregate_profile_table()`.
- Creates a dummy mapping through `mapping_tracker->CreateDummyMapping("[collapsed_stack]")`.
- Uses `stack_profile_tracker->InternCallsite` to reconstruct root-to-leaf callsite hierarchy.

Risks/study notes:
- Malformed lines and invalid counts are silently skipped; import loss is intentionally non-fatal.
- `rfind(' ')` means stack text cannot contain a trailing space-delimited suffix except the count.
- Counts are stored as `double`; large integer sample counts may lose precision at extreme scale.

## `sources/perfetto/src/trace_processor/importers/collapsed_stack/collapsed_stack_trace_reader.h`
Purpose: header for a simple chunked reader for collapsed stack format.

Important symbols/configuration:
- Inherits `ChunkedTraceReader`.
- Stores `TraceProcessorContext*`, `TraceBlobViewReader`, a `DummyMemoryMapping*`, and optional aggregate profile id.
- Comment documents accepted syntax: semicolon-separated frames plus trailing sample count, `#` for comments.

Dependencies/integration:
- Includes `virtual_memory_mapping.h` and generated profiler table headers, matching the `.cc` path from text input to profile tables.

Risks/study notes:
- `OnEventsFullyExtracted` is a no-op, confirming this reader bypasses sorter-based deferred extraction.
- Reader is line-oriented; partial UTF-8/byte chunks are tolerated only insofar as lines are buffered intact.

## `sources/perfetto/src/trace_processor/importers/common/BUILD.gn`
Purpose: central build manifest for the common trace-processor importer infrastructure.

Important symbols/configuration:
- `source_set("common")` aggregates a large collection of trackers, translation tables, clock logic, mapping logic, and shared headers.
- Separate source sets split parser-only types, stats tracking, synthetic TID header, V8 profile parser, and unit tests.
- Public deps expose clock/proto parsing helpers to downstream users.

Dependencies/integration:
- Pulls in storage, sorter, tables, types, ELF/build-id utilities, and protozero-generated trace/common/profiling protos.
- `unittests` target depends on `:common` plus gtest/gmock.

Risks/study notes:
- This target is a broad coupling point; changing headers here affects many importers.
- Duplicate `../../sorter` entry in `deps` is harmless but signals some manifest churn.
- The split between `public_deps` and `deps` matters for downstream include visibility.

## `sources/perfetto/src/trace_processor/importers/common/address_range.h`
Purpose: provides core address interval utilities: immutable `AddressRange`, merge/splice-oriented `AddressSet`, and non-overlapping `AddressRangeMap<Value>`.

Important symbols/configuration:
- `AddressRange` uses half-open `[start, end)` semantics and supports `Contains`, `IntersectWith`, `Overlaps`, hashing.
- `CompareByEnd` sorts ranges by `end()` and enables heterogeneous lookup by raw address.
- `AddressSet::Add/Remove` maintain non-overlapping, non-contiguous ranges.
- `AddressRangeMap` supports strict `Emplace`, containment lookup, overlap iteration, trimming insertion, and destructive overlap replacement.

Dependencies/integration:
- Pure utility header with only STL and Perfetto logging/hash helpers.
- Likely reused by mapping, symbolization, and memory-region importers.

Risks/study notes:
- `FromStartAndSize(start, size)` can overflow `start + size`; no explicit guard beyond constructor ordering.
- Comparator-by-end is subtle: lookup algorithms rely on invariants and `upper_bound` semantics.
- `TrimOverlapsAndEmplace` and `DeleteOverlapsAndEmplace` are the highest-risk logic; they mutate ordered containers while preserving ordering and value associations.

## `sources/perfetto/src/trace_processor/importers/common/address_range_unittest.cc`
Purpose: regression coverage for `AddressRange`, `AddressSet`, and `AddressRangeMap`.

Important symbols/configuration:
- Custom `PrintTo` and `IteratorPointsTo` matcher improve failure readability.
- Tests cover empty/default behavior, half-open semantics, overlap/intersection, strict insertion rules, trimming/deletion overlap policies, and set splicing/merging.

Dependencies/integration:
- Pure gtest/gmock validation of utility semantics; no `TraceProcessorContext` setup required.

Risks/study notes:
- Tests strongly document intended behavior for boundary cases like contiguous merges and empty-range no-ops.
- Good file to study before modifying `AddressRangeMap` algorithms, because the trimming semantics are non-trivial.

## `sources/perfetto/src/trace_processor/importers/common/args_tracker.cc`
Purpose: implements buffered arg collection and flush-to-storage behavior for per-row arg sets.

Important symbols/configuration:
- `AddArg` appends `GlobalArgsTracker::Arg` records with table pointer/column/row identity.
- `Flush` groups args first by key occurrence order, then by `(ptr, col, row)` to build stable arg sets before interning via `GlobalArgsTracker`.
- Writes resulting `ArgSetId` back into the destination dataframe column, branching on legacy nullability encoding.
- `ToCompactArgSet` extracts buffered args without flushing.
- `NeedsTranslation` scans buffered args against an `ArgsTranslationTable`.

Dependencies/integration:
- Relies on `GlobalArgsTracker` for canonical arg-table interning and deduplication.
- Tightly coupled to dataframe legacy nullability APIs and `TraceProcessorContext::global_args_tracker`.

Risks/study notes:
- Flush ordering is deliberate: duplicate-key semantics depend on same-key grouping preserving original relative order.
- `PERFETTO_FATAL` on unsupported nullability means schema evolution here must be coordinated.
- Destructor calls `Flush`, so object lifetime controls commit timing.

## `sources/perfetto/src/trace_processor/importers/common/args_tracker.h`
Purpose: public writer-side API for attaching args to many different storage table row types.

Important symbols/configuration:
- `ArgsTracker::BoundInserter` binds `(dataframe*, column, row)` once and exposes fluent `AddArg`.
- Overloads `AddArgsTo(...)` for many table id types, including slices, counters, metadata, tracks, process/thread rows, Android/winscope/profiler tables.
- Array helper methods track per-key array element indices in `array_indexes_`.
- `CompactArgSet` is a small-vector representation used by translation logic.

Dependencies/integration:
- Includes many generated `*_tables_py.h` headers because the API is intentionally table-aware.
- Uses `TraceProcessorContext` storage accessors to map typed ids to row numbers and arg-set columns.

Risks/study notes:
- Header is high-fanout and compile-heavy.
- Array index tracking keys off raw dataframe pointer, column, row, key; stale reuse would be dangerous if lifetimes were mishandled.
- The API assumes callers know which column stores arg sets for special tables like metadata/track/process/thread.

## `sources/perfetto/src/trace_processor/importers/common/args_translation_table.cc`
Purpose: translates selected raw args into richer/human-readable args during import.

Important symbols/configuration:
- Constructor interns all known translation keys once.
- `NeedsTranslation` delegates to `KeyIdAndTypeToEnum`.
- `TranslateArgs` streams a compact arg set through translation rules: Chrome histogram/user-event/performance-mark/study hashes, view class-name deobfuscation, and Mojo native-symbol-derived method metadata.
- Mojo translation accumulates `mapping_id` and `rel_pc`, then emits either derived method/interface strings or raw fallback args.

Dependencies/integration:
- Uses `TraceStorage` for interning translated strings.
- Depends on `DeobfuscationMappingTable` and a native-symbol map keyed by `(MappingId, rel_pc)`.

Risks/study notes:
- Translation is partial by design: unrecognized args pass through unchanged.
- Mojo method extraction is string-format dependent (`_Sym::IPCStableHash`, optional `()` suffix); upstream symbol format changes would silently degrade output.
- For class-name translation only `flat_key` is matched, not `key`, which is intentional for structured-array paths.

## `sources/perfetto/src/trace_processor/importers/common/args_translation_table.h`
Purpose: declares translation rule storage and translation APIs for imported args.

Important symbols/configuration:
- `KeyType` enumerates supported translation cases.
- Public mutators add Chrome hash translations, native symbol mappings, and deobfuscation mappings.
- `SourceLocation` stores file/function/line metadata for native symbol translation.
- Declares constant raw key strings for every supported translation channel.

Dependencies/integration:
- Depends on `ArgsTracker`, `DeobfuscationMappingTable`, `TraceStorage`, and `ProtoToArgsParser::Key`.
- Defines `std::hash` specialization for `std::pair<MappingId, uint64_t>` to support the native symbol map.

Risks/study notes:
- Header-owned `std::hash` specialization is global and must remain consistent across translation units.
- Translation support is keyed by both string ids and `Variadic::Type`; adding new rules requires updating both rule storage and dispatch.
- The class mixes mutable rule population and read-side translation; initialization order in the larger context matters.

## `sources/perfetto/src/trace_processor/importers/common/args_translation_table_unittest.cc`
Purpose: verifies translation rule registration and rule-detection behavior.

Important symbols/configuration:
- Tests direct hash-to-name translation for histogram, user event, performance mark site/mark, and study hashes.
- Covers deobfuscated class lookup via `DeobfuscationMappingTable`.
- `NeedsTranslation` tests both positive and negative cases, including type mismatch and `flat_key`-based class-name matching.

Dependencies/integration:
- Uses only `TraceStorage` plus `ArgsTranslationTable`/`DeobfuscationMappingTable`.

Risks/study notes:
- Tests validate contract that some rules match by `key`, others by `flat_key`.
- No end-to-end `TranslateArgs` coverage here; behavior of emitted fallback args and Mojo translation is not exercised in this visible subset.

## `sources/perfetto/src/trace_processor/importers/common/chunked_trace_reader.h`
Purpose: base interface for first-stage incremental parsers/tokenizers.

Important symbols/configuration:
- Pure virtual lifecycle: `Parse(TraceBlobView)`, `OnPushDataToSorter()`, `OnEventsFullyExtracted()`.
- Comments define the 3-phase parsing pipeline: chunk ingestion, push to sorter/storage, post-extraction cleanup.

Dependencies/integration:
- Shared contract for binary and text importers, including readers that bypass sorter and write storage directly.

Risks/study notes:
- Interface intentionally leaves buffering strategy to implementations.
- The split between `OnPushDataToSorter` and `OnEventsFullyExtracted` is central to understanding importer responsibilities.

## `sources/perfetto/src/trace_processor/importers/common/clock_converter.cc`
Purpose: post-parse helper that converts trace timestamps into REALTIME or MONOTONIC based on clock snapshot rows already stored.

Important symbols/configuration:
- `MaybeInitialize` lazily builds per-clock `Timeline` maps from `clock_snapshot_table`.
- `FromTraceTime` converts using the nearest surrounding snapshots, clamping to avoid going backward in the target clock.
- `TimeToStr` formats nanoseconds since epoch into UTC ISO-like text.

Dependencies/integration:
- Reads from `TraceStorage::clock_snapshot_table` after import is complete.
- Uses built-in clock ids from proto enums.

Risks/study notes:
- Initialization is one-shot; later clock snapshot inserts would not be seen.
- Backward-moving clocks are handled conservatively with `min(prev extrapolation, next snapshot)`.
- `gmtime` is used directly; thread-safety is platform-dependent, though typical TP usage is likely single-threaded here.

## `sources/perfetto/src/trace_processor/importers/common/clock_converter.h`
Purpose: public API for converting trace time to wall-clock or monotonic values after parsing.

Important symbols/configuration:
- Convenience wrappers: `ToAbsTime`, `ToRealtime`, `ToMonotonic`.
- Hardcodes supported target clocks to REALTIME and MONOTONIC.
- Stores lazily-populated `timelines_` keyed by `ClockId`.

Dependencies/integration:
- Requires `TraceProcessorContext` and previously-populated clock snapshot rows.
- Separate from `ClockTracker`: this is a post-hoc query helper, not live import-time conversion logic.

Risks/study notes:
- API errors when the requested target clock never appeared in the trace.
- Comments make memory-usage intent explicit: only selected clocks are materialized.

## `sources/perfetto/src/trace_processor/importers/common/clock_converter_unittest.cc`
Purpose: tests interpolation/extrapolation behavior of `ClockConverter`.

Important symbols/configuration:
- Fixture builds a minimal `TraceProcessorContext` with storage and machine tracker.
- Tests empty-table failure, trivial one-snapshot conversion, monotonic interpolation, backward realtime behavior, and wall-clock string formatting.

Dependencies/integration:
- Operates directly on `clock_snapshot_table` rows.

Risks/study notes:
- The realtime tests document the clamping behavior when clock values regress.
- Good reference for expected absolute-time formatting output.

## `sources/perfetto/src/trace_processor/importers/common/clock_tracker.cc`
Purpose: wraps `ClockSynchronizer` with trace-time semantics, context ownership, remote offsets, and import-log/stat recording.

Important symbols/configuration:
- `AddSnapshot` has distinct primary vs non-primary behavior: non-primary traces switch from shared synchronizer to their own on first local snapshot.
- `SetGlobalClock` freezes trace-time clock choice once conversions have occurred, and writes metadata.
- `AddDeferredIdentitySync`/`FlushDeferredIdentitySync` support late injection of a zero-offset edge.
- `SetRemoteClockOffset` and timezone getters/setters update shared trace-time state.
- `ClockSynchronizerListenerImpl` increments stats and records detailed conversion errors into import logs with structured args.

Dependencies/integration:
- Uses `TraceProcessorContext` subsystems: `trace_time_state`, `import_logs_tracker`, `stats_tracker`, `metadata_tracker`, and storage-backed string interning.
- Depends on lower-level `ClockSynchronizer` for graph/path conversion.

Risks/study notes:
- Multi-trace behavior is subtle: conversions performed before a non-primary trace switches to its own sync are explicitly tracked and can trigger analysis errors.
- `SetGlobalClock` ownership check prevents one trace file from overriding another’s chosen trace-time clock.
- Deferred identity sync mutates the sync graph on first conversion, so behavior depends on call order.

## `sources/perfetto/src/trace_processor/importers/common/clock_tracker.h`
Purpose: import-time clock conversion API and wrapper around `ClockSynchronizer`.

Important symbols/configuration:
- Hot-path inlined methods: `ToTraceTime` and `Convert`.
- `ToHostTraceTime` applies remote-machine offsets when the current machine is not default.
- Stores both private `sync_` and pointer `active_sync_` to support shared-primary fallback.
- Public low-level controls: `SetGlobalClock`, `SetTraceDefaultClock`, `AddDeferredIdentitySync`.

Dependencies/integration:
- Reads/writes `TraceProcessorContext::trace_time_state`.
- Listener class `ClockSynchronizerListenerImpl` implements `ClockSynchronizerListener`.

Risks/study notes:
- Performance-sensitive logic is inlined; correctness changes here affect parser hot paths.
- Comments are unusually useful: they explain the intended state machine for primary vs non-primary traces and deferred identity clocks.
- `num_conversions_` is part correctness instrumentation, not just metrics.

## `sources/perfetto/src/trace_processor/importers/common/clock_tracker_unittest.cc`
Purpose: extensive behavioral coverage for clock graph conversion and multi-trace clock semantics.

Important symbols/configuration:
- Fixture initializes many context subsystems because clock tracking touches stats, metadata, import logs, machines, and trace-time state.
- Tests include forward/backward clock motion, multi-hop graph resolution, sequence-scoped clocks, cache correctness/invalidation, remote machine offsets, explicit trace-time/default clocks, deferred identity sync, and non-primary/shared-sync switching.

Dependencies/integration:
- Exercises `ClockTracker` against real `ClockSynchronizer` behavior rather than mocks.

Risks/study notes:
- This file is the best specification for intended semantics; comments explain tricky cases clearly.
- Coverage is broad enough that clock changes should be studied against these cases first.
- There is no visible dedicated test for import-log payload details, only conversion outcomes and cache hits.

## `sources/perfetto/src/trace_processor/importers/common/cpu_tracker.cc`
Purpose: initializes per-machine CPU rows and populates optional CPU metadata.

Important symbols/configuration:
- Constructor preallocates `kMaxCpusPerMachine` rows in `CpuTable`, filling only `machine_id`.
- `SetCpuInfo` calls `GetOrCreateCpu`, then mutates processor string, cluster id, and optional capacity.

Dependencies/integration:
- Uses `MachineTracker` to derive machine-specific `ucpu_offset_`.
- Writes directly into `CpuTable`.

Risks/study notes:
- Preallocation is a deliberate storage/layout tradeoff to preserve ordering between `cpu` and `ucpu`.
- Large fixed preallocation can be memory-heavy across many machines.

## `sources/perfetto/src/trace_processor/importers/common/cpu_tracker.h`
Purpose: maps machine-local CPU numbers to globally unique `CpuTable::Id` values with stable ordering guarantees.

Important symbols/configuration:
- `kMaxCpusPerMachine = 4096`; `ucpu = machine_id * kMaxCpusPerMachine + cpu`.
- `GetOrCreateCpu` checks bounds, marks `cpu_ids_`, and backfills the optional `cpu` column in the preallocated row.
- `MarkCpuValid` updates the table row but notably does not set the `cpu_ids_` bit.

Dependencies/integration:
- Relies on preallocated `CpuTable` rows inserted by constructor.

Risks/study notes:
- `MarkCpuValid` not setting `cpu_ids_` means a later `GetOrCreateCpu` will repeat the row mutation; harmless but easy to miss.
- Bound checking assumes CPU indices always fit the fixed maximum.
- The id scheme is ABI-like for downstream joins: changing `kMaxCpusPerMachine` would be disruptive.

## `sources/perfetto/src/trace_processor/importers/common/create_mapping_params.h`
Purpose: value object for deduplicating or hashing mapping-creation parameters.

Important symbols/configuration:
- Fields cover memory range, file offsets, load bias, name, and optional `BuildId`.
- `ToTuple`, `operator==`, and `PerfettoHashValue` make it usable as a hash-map key.

Dependencies/integration:
- Uses `AddressRange` and `BuildId`; likely consumed by mapping trackers/caches.

Risks/study notes:
- Comments encode ELF assumptions: `start_offset` is presumed 0 for all file mappings.
- Since equality/hash include `name` and `build_id`, semantically identical mappings with inconsistent metadata would not dedupe.

## `sources/perfetto/src/trace_processor/importers/common/deobfuscation_mapping_table.cc`
Purpose: stores and resolves Java class/member deobfuscation mappings, optionally by package/version.

Important symbols/configuration:
- `AddClassTranslation` inserts per-package class mapping and records the first package as `default_package_id_`.
- `TranslateClass` has overloads with and without explicit package.
- `TranslateMember` resolves member names inside a translated class.

Dependencies/integration:
- Used by `ArgsTranslationTable` for deobfuscating `android_view_dump` class names.

Risks/study notes:
- Default-package fallback is intentionally lossy when multiple package ids exist; the first inserted package wins for package-less lookups.
- Duplicate class insertion returns `false` rather than merging.

## `sources/perfetto/src/trace_processor/importers/common/deobfuscation_mapping_table.h`
Purpose: declaration of the per-package deobfuscation mapping store.

Important symbols/configuration:
- `PackageId` is `(package_name, version_code)` with custom hash.
- Internal structure is nested: package -> obfuscated class -> `{deobfuscated_class_name, members}`.
- Comment notes current fallback to `default_package_id_` because arguments do not yet carry package version.

Dependencies/integration:
- Uses `StringId` for all class/member names, keeping storage interned.

Risks/study notes:
- The header comment explicitly flags an incomplete design around package-version-aware arguments.
- Behavior depends on insertion order for default package resolution.

## `sources/perfetto/src/trace_processor/importers/common/deobfuscation_mapping_table_unittest.cc`
Purpose: validates class/member translation and default-package fallback behavior.

Important symbols/configuration:
- Covers empty table, single-package translation, multiple-package ambiguity, and member lookup.

Dependencies/integration:
- Uses interned strings from `TraceStorage`, but otherwise isolates the table.

Risks/study notes:
- The multiple-insert test documents that package-less translation uses only the first inserted package.
- There is no coverage for duplicate insertion rejection beyond implicit behavior.

## `sources/perfetto/src/trace_processor/importers/common/event_tracker.cc`
Purpose: records counter events and resolves thread-scoped process counters into final process or fallback thread tracks at flush time.

Important symbols/configuration:
- `PushCounter` inserts into `counter_table`, with optional immediate arg attachment.
- `PushProcessCounterForThread` stores unresolved counter rows plus `utid` and semantic counter kind.
- `FlushPendingEvents` resolves `utid -> upid` and interns the right track blueprint/dimensions depending on counter variant (`OomScoreAdj`, `MmEvent`, `RssStat`, `JsonCounter`, `DmabufRssStat`).

Dependencies/integration:
- Uses `TrackTracker`, `tracks::*Blueprint`, `ArgsTracker`, thread table, and storage counter table.
- Relies on process/thread association being available by end-of-trace.

Risks/study notes:
- Pending counters are inserted with `kInvalidTrackId`; forgetting to flush would leave broken rows.
- If thread-to-process resolution never happens, data is preserved on fallback thread tracks rather than dropped.
- Track choice depends on `std::variant` index ordering.

## `sources/perfetto/src/trace_processor/importers/common/event_tracker.h`
Purpose: public API for pushing counters and deferring process-track resolution when only thread context is known.

Important symbols/configuration:
- Defines semantic marker structs for process counters and a `std::variant` alias `ProcessCounterForThread`.
- `SetArgsCallback` allows ad hoc arg injection on new counter rows.
- Maintains `pending_upid_resolution_counter_` until `FlushPendingEvents()`.

Dependencies/integration:
- Minimal wrapper around storage and track-resolution infrastructure; context wiring happens in `.cc`.

Risks/study notes:
- Header documents only counters despite class comment mentioning sched events/instants; visible implementation is counter-focused.
- Deferred-resolution behavior means consumers must respect end-of-trace flush semantics.

## `sources/perfetto/src/trace_processor/importers/common/event_tracker_unittest.cc`
Purpose: basic test that counter insertion writes expected rows.

Important symbols/configuration:
- Fixture initializes storage, stats, process/track/cpu trackers, and `EventTracker`.
- `CounterDuration` inserts several counters on one CPU-frequency track and checks timestamps/values.

Dependencies/integration:
- Uses `TrackTracker` and `tracks::kCpuFrequencyBlueprint`.

Risks/study notes:
- Coverage is narrow: no pending-upid resolution, fallback track behavior, or args callback testing in this visible file.
- Still useful as a minimal sanity check for counter table writes.

## `sources/perfetto/src/trace_processor/importers/common/flow_tracker.cc`
Purpose: tracks begin/step/end flow events and materializes `FlowTable` edges between slices.

Important symbols/configuration:
- `Begin`, `Step`, `End` overloads work either directly on `SliceId` or by binding to the currently-open slice on a `TrackId`.
- Pending end events can wait for the next slice on a track via `pending_flow_ids_map_`.
- `GetFlowIdForV1Event` maps legacy v1 `(source_id, cat, name)` tuples onto synthetic `FlowId`s.
- `InsertFlow` optionally adds `name`/`cat` args for v1 flows.

Dependencies/integration:
- Uses `SliceTracker` to discover the topmost open slice on a track.
- Writes rows into `FlowTable` and increments stats on invalid/missing flow structure.

Risks/study notes:
- Direction is corrected by comparing slice timestamps, not by call order.
- Missing enclosing slices are counted and ignored.
- `close_flow` controls lifecycle; misuse can leak or prematurely remove flow state.

## `sources/perfetto/src/trace_processor/importers/common/flow_tracker.h`
Purpose: declaration of flow state management between slices/tracks.

Important symbols/configuration:
- Maintains active flow origin map, pending track-bound flow ends, legacy v1 id maps, and interned arg keys for `name`/`cat`.
- Exposes both raw edge insertion and higher-level flow lifecycle APIs.

Dependencies/integration:
- Depends on storage ids and `TraceProcessorContext`; actual slice interaction is implementation-side.

Risks/study notes:
- `v1_id_counter_` is `uint32_t` while `FlowId` is `uint64_t`; enough for typical use but still a finite local id pool.
- The legacy v1 path carries extra arg metadata not present in raw `FlowId` usage.

## `sources/perfetto/src/trace_processor/importers/common/flow_tracker_unittest.cc`
Purpose: validates flow creation across explicit binding, pending-next-slice binding, nested slices, stepping, and timestamp-based direction correction.

Important symbols/configuration:
- Fixture wires `SliceTracker` begin callback to `FlowTracker::ClosePendingEventsOnTrack`.
- Tests show how flows interact with slice nesting and scoped slices.

Dependencies/integration:
- Uses real `SliceTracker`, `ArgsTranslationTable`, `SliceTranslationTable`, storage, and stats context.

Risks/study notes:
- This is the clearest spec for the pending-end behavior.
- The direction-correction test documents that earlier timestamp wins as `slice_out` even if the event call happened later.

## `sources/perfetto/src/trace_processor/importers/common/global_args_tracker.cc`
Purpose: trivial constructor definition for the global arg interning service.

Important symbols/configuration:
- Only stores the `TraceStorage*`.

Dependencies/integration:
- All significant behavior is inline in the header.

Risks/study notes:
- Real semantics are header-defined; changes here are unlikely unless initialization grows.

## `sources/perfetto/src/trace_processor/importers/common/global_args_tracker.h`
Purpose: globally interns arg sets into the shared `ArgTable`, with duplicate-key resolution and hash-based arg-set deduplication.

Important symbols/configuration:
- `CompactArg` and `Arg` capture logical arg content, with `Arg` adding row-binding metadata.
- `UpdatePolicy` determines same-key behavior: skip or replace.
- `AddArgSet` filters valid args, hashes canonicalized content, reuses existing arg-set ids on digest hit, otherwise writes new arg-table rows.

Dependencies/integration:
- Used by `ArgsTracker::Flush`.
- Writes `tables::ArgTable::Row` entries and uses `TraceStorage::GetIdForVariadicType`.

Risks/study notes:
- Dedup uses only hash lookup, with no visible collision verification; correctness relies on Murmur hash being effectively collision-free in practice.
- `flat_key` is not hashed because it is assumed derivable from `key`; that is a semantic assumption worth remembering.
- Same-key grouping must already be established by caller, as the implementation only compares adjacent entries.

## `sources/perfetto/src/trace_processor/importers/common/global_metadata_tracker.cc`
Purpose: manages global metadata rows across machine/trace scopes, including update-in-place for singletons and dynamic keys.

Important symbols/configuration:
- Constructor interns all static metadata names and key-type names.
- `SetMetadata` updates or inserts `kSingle` metadata, with special handling for `trace_uuid`:
  - mirrors value into a crash key;
  - upgrades a preexisting global `trace_uuid` row to trace-scoped when trace id becomes known.
- `AppendMetadata` inserts `kMulti` entries.
- `GetMetadata` reads back supported singleton values.
- `SetDynamicMetadata` allows arbitrary string keys.

Dependencies/integration:
- Uses metadata schema arrays (`kNames`, `kKeyTypes`, `kScopes`, `kValueTypes`) from storage metadata definitions.
- Writes directly to `MetadataTable`.

Risks/study notes:
- Only `kInt`, `kString`, and `kJson` writes are supported here; unsupported `Variadic` types fatal.
- Scope enforcement is strict via `PERFETTO_CHECK`.
- `trace_uuid` special-casing is important for startup ordering between storage setup and trace-id assignment.

## `sources/perfetto/src/trace_processor/importers/common/global_metadata_tracker.h`
Purpose: declaration of a scoped metadata writer/reader across all traces and machines.

Important symbols/configuration:
- `MetadataEntry` side index keys rows by `(name, machine_id, trace_id)`.
- Public API separates singleton set/get, multi append, and dynamic-key set.
- `GetContextIds` centralizes scope-to-context validation.

Dependencies/integration:
- Works with generated `MetadataTable` row types and `storage/metadata.h` enumerations.

Risks/study notes:
- Side index only supports singleton dedup; multi-valued entries intentionally bypass it.
- Context scoping is part of the public contract; misuse becomes a hard check failure.

## `sources/perfetto/src/trace_processor/importers/common/global_stats_tracker.cc`
Purpose: global writer-side facade for the `StatsTable`, keyed by stat definition plus optional machine/trace/index context.

Important symbols/configuration:
- Constructor interns stat metadata and eagerly zero-emits all global single-value stats.
- `Set*`/`Increment*`/`Get*` APIs handle single and indexed stats.
- `FindOrInsertRow` materializes or reuses storage rows with a side index.
- `ZeroSingleStatsForContext` prepopulates all single stats for a given scope/context with value 0.

Dependencies/integration:
- Relies on static arrays in `storage/stats.h` for names, descriptions, scopes, types, severities, and sources.
- Writes into `StatsTable` with contextual `machine_id` and `trace_id`.

Risks/study notes:
- Pre-zeroing is a compatibility mechanism for SQL/JSON consumers expecting all singleton stat rows to exist.
- Like metadata, scope/context enforcement is strict.
- Indexed stats remain sparse by design.

## `sources/perfetto/src/trace_processor/importers/common/global_stats_tracker.h`
Purpose: declaration and rationale for the global stats facade.

Important symbols/configuration:
- Public APIs cover scoped set/get/increment for single and indexed stats, plus convenience wrappers for global-scope stats.
- `TraceExecutionTimeIntoStats` returns an RAII scope-exit helper that records wall time into a global stat.
- Large comment on `ZeroSingleStatsForContext` explains backward-compatibility requirements with legacy stats exposure in SQL and JSON.

Dependencies/integration:
- Uses `StatsTable`, `storage/stats.h`, and `base::OnScopeExit`/wall-time helpers.

Risks/study notes:
- The comment block is important design documentation: removing eager zeroing would break query/export contracts.
- Side index keys include context and optional index, so row identity is precise but tightly coupled to `stats.h` declarations.

## `sources/perfetto/src/trace_processor/importers/common/global_stats_tracker_unittest.cc`
Purpose: validates scoping, update semantics, indexed stats behavior, and misuse checks for `GlobalStatsTracker`.

Important symbols/configuration:
- Tests global-scope context ignoring, machine+trace scoping, increment behavior, indexed stats, row reuse on updates, and crash-on-contract-violation cases.
- Also asserts no current stat uses `kMachine` or `kTrace` scope alone.

Dependencies/integration:
- Works directly with `TraceStorage` plus `GlobalStatsTracker`.

Risks/study notes:
- Death tests document strict programmer-error handling for wrong scope/type usage.
- The final scope-audit test is a guard against future `stats.h` changes without corresponding coverage.
