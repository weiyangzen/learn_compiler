## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_tokenizer.cc`
- Purpose: chunked FXT tokenizer that reassembles variable-length records, resolves provider-local string/thread tables, and routes data either directly into trace state or through a `TraceSorter::Stream<FuchsiaRecord>` for timestamp ordering.
- Important symbols: record/metadata type constants, `Parse` state machine around `leftover_bytes_`, `ParseRecord`, `RegisterProvider`, `proto_trace_data_` accumulation for embedded Perfetto blobs, and `process_id_` lookup used to extract process koids from thread kernel-object args.
- Dependencies: `FuchsiaTraceParser`, `fuchsia_trace_utils::RecordCursor`/`TicksToNs`, `ProtoTraceReader`, `ClockTracker`, `ProcessTracker`, `StatsTracker`, `TraceStorage`, and `TraceSorter`.
- Integration role: front-end for Fuchsia traces inside trace processor; emits sorted `FuchsiaRecord`s to the parser and hands concatenated embedded Perfetto proto blobs to `ProtoTraceReader` after each parse pass.
- Risks: frequent raw `reinterpret_cast<const uint64_t*>` header reads assume safe alignment; invalid string/thread refs mostly degrade via stats increments and silent drops; kernel thread handling includes a documented “gross hack” mutating parser thread state directly and truncates 64-bit koids to 32-bit Perfetto ids.
- Study notes: event and scheduler records are timestamp-normalized via boottime clock snapshots before entering the sorter; blob type `3` is special-cased as embedded Perfetto data; provider switching depends on metadata records, so malformed metadata can invalidate all following non-metadata records.

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_tokenizer.h`
- Purpose: declares the FXT tokenizer as a `ChunkedTraceReader`.
- Important symbols: `ProviderInfo` with per-provider `string_table`, `thread_table`, `ticks_per_second`, and lookup helpers; members `stream_`, `parser_`, `leftover_bytes_`, `proto_trace_reader_`, `providers_`, `current_provider_`.
- Dependencies: common chunked reader/clock/sorter infrastructure, `FuchsiaRecord`, `FuchsiaTraceParser`, `ProtoTraceReader`, `TraceStorage`.
- Integration role: owns both the sorted FXT event path and the embedded Perfetto proto path.
- Risks: provider lookup helpers default to null string / `{0,0}` thread info, so unresolved refs can propagate as empty values unless caller explicitly checks stats.

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_utils.cc`
- Purpose: implements low-level FXT decoding helpers and cursor-based safe record reads.
- Important symbols: inline-string markers, `IsInlineString`, `IsInlineThread`, overflow-aware `TicksToNs`, `ArgValue::ToStorageVariadic`, and `RecordCursor` read helpers for timestamps, strings, threads, blobs, and word ranges.
- Dependencies: `TraceStorage`, `Variadic`, `FuchsiaThreadInfo`, `base::StringView`.
- Integration role: shared utility layer used by tokenizer/parser code to decode FXT binary layout without duplicating bounds checks.
- Risks: `TicksToNs` uses manual split arithmetic and returns `-1` on zero ticks-per-second or overflow; `ReadWords` intentionally advances `word_index_` even on failure, so callers must treat a failed read as terminal for that cursor flow.
- Study notes: blob reads append only `num_bytes` while advancing by padded word count, matching FXT’s 64-bit word packing.

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_utils.h`
- Purpose: declares FXT bitfield extraction, value container, and cursor API.
- Important symbols: `ReadField<T>`, `ArgValue` tagged union with factory/accessors for FXT arg types, `RecordCursor`.
- Dependencies: logging checks, string view, `FuchsiaRecord` types, `TraceStorage`, `Variadic`.
- Integration role: ABI-facing decoding contract for FXT import code.
- Risks: `ReadField` computes masks with bit shifts and assumes sane `begin/end`; `ArgValue` accessors rely on debug-only `PERFETTO_DCHECK` for type correctness.
- Study notes: `RecordCursor` works in fixed 64-bit “word” units regardless of host platform.

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_utils_unittest.cc`
- Purpose: minimal unit test coverage for `TicksToNs`.
- Important symbols: `FuchsiaTraceUtilsTest.TicksToNs`.
- Dependencies: gtest/gmock and `fuchsia_trace_utils.h`.
- Integration role: verifies normal conversion, overflow-avoidance path, and overflow detection.
- Risks: coverage is narrow; no tests here for `RecordCursor`, inline string/thread decoding, or `ArgValue` conversion behavior.

## `sources/perfetto/src/trace_processor/importers/gecko/BUILD.gn`
- Purpose: defines build targets for Gecko importer pieces.
- Important symbols/configuration: `source_set("gecko_event")` for shared event type header; `source_set("gecko")` for tokenizer/parser implementation.
- Dependencies: storage/tables/sorter/common importer utilities plus JSON helper targets.
- Integration role: keeps event type reusable while bundling parser/tokenizer as the actual importer unit.
- Risks: no test target is declared in this file, so importer validation likely lives elsewhere or is absent in this subset.

## `sources/perfetto/src/trace_processor/importers/gecko/gecko_event.h`
- Purpose: defines the sorter payload type for Gecko import.
- Important symbols: `GeckoEvent` variant over `ThreadMetadata`, `StackSample`, and `Marker`; `MarkerPhase` wire-format enum; marker raw JSON payload fields.
- Dependencies: `StringPool::Id`, profiler table ids, `std::variant`, heap storage for marker JSON.
- Integration role: stable event boundary between tokenizer and parser.
- Risks: marker payload is copied as raw bytes and flattened later, so large marker data can increase memory pressure; `MarkerPhase` values must remain aligned with Firefox wire format.

## `sources/perfetto/src/trace_processor/importers/gecko/gecko_trace_parser.cc`
- Purpose: consumes sorted Gecko events and writes threads, samples, and markers into Perfetto tables/trackers.
- Important symbols: `kFirefoxMarkerBlueprint`, `ParseThreadMetadata`, `ParseStackSample`, `ParseMarker`, and top-level `Parse`.
- Dependencies: `ProcessTracker`, `SliceTracker`, `TrackTracker`, `StackProfileTracker`, JSON arg flattener, storage tables.
- Integration role: back-end for Gecko importer after tokenizer has resolved stacks, names, and timestamps.
- Risks: interval start/end markers rely on slice-tracker LIFO matching by `(utid, category, name)` only; concurrent same-name markers on a track are called out as malformed/uncommon and may mismatch.
- Study notes: marker `data` is flattened under a `data.*` namespace, preserving raw nested JSON semantics as Perfetto args.

## `sources/perfetto/src/trace_processor/importers/gecko/gecko_trace_parser.h`
- Purpose: declares Gecko parser sink for sorter output.
- Important symbols: `Parse(int64_t, GeckoEvent)` plus per-variant helpers.
- Dependencies: `GeckoEvent`, `TraceSorter::Sink`, `TraceProcessorContext`.
- Integration role: narrow sink interface used by `GeckoTraceTokenizer`’s sorter stream.
- Risks: no explicit error surface; malformed events must be handled defensively in implementation.

## `sources/perfetto/src/trace_processor/importers/gecko/gecko_trace_tokenizer.cc`
- Purpose: parses whole Gecko JSON profiles, supports both legacy and preprocessed schemas, builds callsites/samples/markers, and pushes normalized `GeckoEvent`s into the sorter.
- Important symbols: internal `GeckoThread`/`LegacyTable`, JSON parsing helpers (`ParseFrameTable`, `ParseStackTable`, `ParseSamplesTable`, `ParseMarkersTable`, `ParseGeckoProfile`), frame interning, and `Process*` routines for stacks/samples/markers.
- Dependencies: `SimpleJsonParser`, `ClockTracker`, `StackProfileTracker`, `MappingTracker`, `TraceStorage`, `GeckoTraceParser`.
- Integration role: importer front-end for Firefox/Gecko profiler exports; resolves string tables, stack tables, shared blocks, marker categories, and converts file-clock milliseconds to trace time.
- Risks: whole input is buffered in `pending_json_` until `OnPushDataToSorter`, so memory use scales with entire file; many malformed rows are skipped by bounds checks rather than reported; shared/thread mixing logic assumes either legacy or preprocessed compatibility but has limited validation.
- Study notes: frame names like `"foo (in libbar)"` are split to create/reuse dummy mappings; marker arrays are treated as index-aligned and truncated to the smallest length.

## `sources/perfetto/src/trace_processor/importers/gecko/gecko_trace_tokenizer.h`
- Purpose: declares Gecko tokenizer and its helper APIs.
- Important symbols: `Callsite`, `ProcessPreprocessedFramesAndStacks`, `ProcessLegacyFramesAndStacks`, sample/marker processors, `InternFrame`, `pending_json_`, `trace_file_clock_`, mapping caches.
- Dependencies: chunked reader, sorter stream, storage/context, flat hash map for mapping dedup.
- Integration role: owns full-profile buffering and the callsite/mapping reconstruction path before handing events to the parser.
- Risks: `OnEventsFullyExtracted` is a no-op, so all completion work must happen in `OnPushDataToSorter`; tokenizer design assumes full JSON document availability by end-of-input.

## `sources/perfetto/src/trace_processor/importers/generic_kernel/BUILD.gn`
- Purpose: build definition for generic-kernel proto importer module.
- Important symbols/configuration: `source_set("full")` with module/parser headers and sources.
- Dependencies: protozero-generated `generic_kernel`/common/trace protos, storage/types/common importer layers, proto importer module base.
- Integration role: compiles the module that plugs generic-kernel packet fields into the proto importer pipeline.
- Risks: none visible beyond standard dependency tight-coupling to generated proto field sets.

## `sources/perfetto/src/trace_processor/importers/generic_kernel/generic_kernel_module.cc`
- Purpose: wires trace packet field numbers to `GenericKernelParser` entry points.
- Important symbols: constructor `RegisterForField(...)` calls and `ParseTracePacketData` switch.
- Dependencies: `TracePacket` pbzero decoder, `GenericKernelParser`, `ProtoImporterModule`.
- Integration role: dispatch layer between generic trace packet decoding and semantic parser logic.
- Risks: switch has no default logging/error path, so unknown registered field mismatches would silently do nothing; field registration must stay in sync with proto schema.

## `sources/perfetto/src/trace_processor/importers/generic_kernel/generic_kernel_module.h`
- Purpose: declares `GenericKernelModule`.
- Important symbols: module constructor, overridden `ParseTracePacketData`, embedded `GenericKernelParser parser_`.
- Dependencies: parser types, parser header, proto importer module, trace packet decoder types.
- Integration role: importer-module interface boundary for generic-kernel packets.
- Risks: thin wrapper only; behavior is entirely parser-driven.

## `sources/perfetto/src/trace_processor/importers/generic_kernel/generic_kernel_parser.cc`
- Purpose: parses generic kernel proto events for task states, task rename, process tree, CPU frequency, and GPU frequency.
- Important symbols: pending-state helpers, constructor-interned task-state strings, `ParseGenericTaskStateEvent`, `GetUtidForState`, `PushSchedSwitch`, `ParseGenericProcessTree`, `ParseGenericCpuFrequencyEvent`, `ParseGenericGpuFrequencyEvent`.
- Dependencies: process/sched/thread-state/gpu/track/event/stats trackers, generic kernel pbzero decoders, storage/context.
- Integration role: semantic backend for platform-neutral kernel scheduling/process/frequency data in trace packets.
- Risks: context-switch reconstruction is asynchronous and timestamp-sensitive; `PushSchedSwitch` only patches hanging end-state if close timestamp exactly matches, so out-of-order or coarse timestamps can lose end-state fidelity; invalid state ordering increments stats and drops events.
- Study notes: task creation/destruction is modeled explicitly via `ProcessTracker::StartNewThread/EndThread`; CPU frequency is stored as counter in kHz derived from Hz/1000.

## `sources/perfetto/src/trace_processor/importers/generic_kernel/generic_kernel_parser.h`
- Purpose: declares parser API and internal scheduling state model.
- Important symbols: public parse methods, `SchedSwitchType` enum, `pending_state_per_utid_`, interned task-state string ids.
- Dependencies: `protozero::ConstBytes`, `SchedEventState`, forward `TraceProcessorContext`.
- Integration role: stateful parser object embedded in the proto importer module.
- Risks: declares `TaskStateToStringId(size_t)` but no implementation is visible here or in the `.cc`; either unused dead API or a maintenance trap. Also relies on `UniqueTid`/`StringId` types through transitive includes.

## `sources/perfetto/src/trace_processor/importers/i2c/BUILD.gn`
- Purpose: build target for the I2C tracker.
- Important symbols/configuration: `source_set("full")` with `i2c_tracker.cc/.h`.
- Dependencies: sorter/storage/types/common importer layers.
- Integration role: packages tracker for use by other importers that decode I2C trace events.
- Risks: no tests or companion parser sources are visible in this subset.

## `sources/perfetto/src/trace_processor/importers/i2c/i2c_tracker.cc`
- Purpose: tracks in-flight I2C transactions per thread/adapter and emits begin/end slices.
- Important symbols: constructor pre-interning adapter names `i2c-%zu`, `Enter`, `Exit`, `inflight_i2c_ops_`.
- Dependencies: `TrackTracker`, `SliceTracker`, `TraceStorage`, base string formatting.
- Integration role: lightweight state machine shared by importers that see `i2c_read`/`i2c_write`/`i2c_result` style events.
- Risks: no bounds check on `adapter_nr` before indexing fixed `i2c_adapter_to_string_id_`; invalid large adapter ids would index out of range. Matching logic only checks the most recent stack entry per thread, so unexpected nesting/order is silently ignored.
- Study notes: `msg_nr` is stored as `msg_nr + 1`, while exit matches against `nr_msgs`, reflecting zero-based message numbering on entry vs count on exit.

## `sources/perfetto/src/trace_processor/importers/i2c/i2c_tracker.h`
- Purpose: declares the I2C transaction tracker.
- Important symbols: `kMaxI2cAdapters = 256`, `I2cAdapterMessageCount`, `Enter`, `Exit`, `inflight_i2c_ops_`.
- Dependencies: flat hash map, slice/track trackers, storage/context, `Destructible`.
- Integration role: reusable tracker service attached to trace processor context lifetime.
- Risks: comments describe per-adapter/per-thread tracking, but implementation stores a vector per `UniqueTid` and only examines `back()`, so behavior is effectively stack-like rather than keyed lookup.

## `sources/perfetto/src/trace_processor/importers/instruments/BUILD.gn`
- Purpose: build rules for macOS Instruments importer pieces, gated by feature flag.
- Important symbols/configuration: always-built `source_set("row")`; conditional `source_set("instruments")` under `enable_perfetto_trace_processor_mac_instruments`.
- Dependencies: Expat, base/public/trace_processor headers, trace protos, storage/sorter/types/common importer utilities.
- Integration role: separates shared row types from optional parser/tokenizer implementation compiled only when mac Instruments support is enabled.
- Risks: feature-flag mismatch is guarded in source with `#error`, so GN/build config must be correct.

## `sources/perfetto/src/trace_processor/importers/instruments/instruments_xml_tokenizer.cc`
- Purpose: streaming XML tokenizer for `xctrace export ... --xpath` output, extracting signpost-based clock sync rows and CPU sample rows.
- Important symbols: `Impl` state machine around Expat callbacks, element/ref caching maps, `RowDataTracker data_`, `stream_` to `RowParser`, `ToTraceTimestamp`, `GetOrInsertByRef`.
- Dependencies: Expat, `ClockTracker`, `RowDataTracker`, `RowParser`, `TraceSorter`, `BuildId`, storage/context.
- Integration role: importer front-end for Instruments XML; converts repeated XML `id/ref` structure into deduplicated row/backtrace/frame/binary objects and clock snapshots.
- Risks: parser assumes `id` or `ref` is the first XML attribute and uses `PERFETTO_DCHECK`; malformed but syntactically valid exports could misparse in release if this invariant breaks. Multiple `CharacterData` callbacks per element are not accumulated, so split text nodes would overwrite/partially parse values. Caches use raw pointers into `std::map` values, forcing pointer-stability constraints.
- Study notes: rows with `backtrace` are treated as samples; rows without `backtrace` but with subsystem `dev.perfetto.clock_sync` create file-clock to boottime snapshots.

## `sources/perfetto/src/trace_processor/importers/instruments/instruments_xml_tokenizer.h`
- Purpose: declares the XML tokenizer wrapper with PIMPL.
- Important symbols: `Parse`, `OnPushDataToSorter`, nested forward-declared `Impl`.
- Dependencies: chunked reader, trace blob view, row/sorter/context types.
- Integration role: public importer-facing shell around Expat-driven implementation.
- Risks: completion semantics depend entirely on `OnPushDataToSorter` calling `Impl::End`; `OnEventsFullyExtracted` does nothing.

## `sources/perfetto/src/trace_processor/importers/instruments/row.h`
- Purpose: shared data model for parsed Instruments rows and cached XML entities.
- Important symbols: id typedefs, `kNullId`, `Binary`, `Frame`, `Process`, `Thread`, `Backtrace`, `alignas(8) Row`.
- Dependencies: `StringPool::Id`, `BuildId`, STL containers/strings.
- Integration role: in-memory interchange format between tokenizer, data tracker, and row parser.
- Risks: ids are plain `uint32_t` aliases, so type confusion is possible; `Row` leaves scalar members without default initialization except some ids.

## `sources/perfetto/src/trace_processor/importers/instruments/row_data_tracker.cc`
- Purpose: stores deduplicated rows’ referenced objects and hands back stable numeric ids plus pointers.
- Important symbols: `NewThread/GetThread`, `NewProcess/GetProcess`, `NewFrame/GetFrame`, `NewBacktrace/GetBacktrace`, `NewBinary/GetBinary`.
- Dependencies: `RowDataTracker` types and `PERFETTO_DCHECK`.
- Integration role: backing store for XML tokenizer’s `id/ref` entity reuse and row parser lookups.
- Risks: returned pointers point into `std::vector` storage, so callers must not hold them across further `emplace_back` on the same vector; current code appears to use them transiently.

## `sources/perfetto/src/trace_processor/importers/instruments/row_data_tracker.h`
- Purpose: declares the row data storage container.
- Important symbols: `IdPtr<T>` and per-entity create/get methods; backing vectors for threads/processes/frames/backtraces/binaries.
- Dependencies: `row.h`.
- Integration role: simple indexed arena for importer-local entities.
- Risks: no const APIs or bounds checks beyond debug assertions; ids are 1-based to reserve `0` as null.

## `sources/perfetto/src/trace_processor/importers/instruments/row_parser.cc`
- Purpose: converts sorted Instruments `Row` samples into Perfetto process/thread/stack sample tables and mappings.
- Important symbols: `Parse`, `GetDummyMapping`, `binary_to_mapping_`, `dummy_mappings_`.
- Dependencies: process/mapping/stack-profile trackers, address-range/mapping types, `RowDataTracker`, storage/context, `BuildId`.
- Integration role: back-end for Instruments importer after XML tokenization and clock synchronization.
- Risks: assumes every parsed sample row has valid `thread->process`; missing binary data falls back to per-process dummy mappings, which preserves samples but reduces symbol/mapping fidelity. Non-leaf PC adjustment (`--pc`) is heuristic and architecture-agnostic.
- Study notes: uses binary `load_addr`/`max_addr` to synthesize user mappings and interns frames relative to mapping base; sample rows are inserted into `instruments_sample_table`.

## `sources/perfetto/src/trace_processor/importers/instruments/row_parser.h`
- Purpose: declares row parser sorter sink.
- Important symbols: `Parse(int64_t, Row)`, `GetDummyMapping`, binary/dummy mapping caches.
- Dependencies: flat hash map, virtual memory mapping types, row/storage/context headers.
- Integration role: parser endpoint used by `InstrumentsXmlTokenizer`’s sorter stream.
- Risks: mapping caches key on importer-local ids and `UniquePid`; correctness depends on tokenizer dedup behavior.

## `sources/perfetto/src/trace_processor/importers/json/BUILD.gn`
- Purpose: build rules for legacy JSON trace importer and tokenizer tests.
- Important symbols/configuration: `source_set("json")` and `perfetto_unittest_source_set("unittests")`.
- Dependencies: storage/sorter/tables/types/common utilities, V8 profile parser, systrace importer pieces, JSON arg/parser helpers.
- Integration role: packages Chrome/legacy JSON trace ingestion path and associated tokenizer tests.
- Risks: parser/tokenizer share many transitive dependencies, reflecting broad legacy-format surface area.

## `sources/perfetto/src/trace_processor/importers/json/json_trace_parser.cc`
- Purpose: semantic parser for sorted JSON trace events, systrace lines, async/flow events, counters, metadata, thread-state rows, and legacy V8 profile-related signals.
- Important symbols: `ParseJsonPacket`, `ParseSystraceLine`, helper `MaybeExtractFlowIdentifier`, `AsyncSliceTypeForPhase`, `MaybeAddFlow`, and constructor-interned sort-index/running string ids.
- Dependencies: process/cpu/event/flow/slice/track/track-compressor/stats trackers, systrace parser, storage tables, JSON arg flattener.
- Integration role: back-end for `JsonTraceTokenizer`; translates `JsonEvent` objects into Perfetto slices/counters/flow/thread-state metadata.
- Risks: many malformed cases only increment stats and return; string-valued pid/tid are intentionally abused as interned string ids for “compact” traces, which is convenient but brittle. Metadata parsing quietly ignores unknown keys and event shapes.
- Study notes: thread-state `'T'` events can also populate `sched_slice_table` when state is `"Running"` with a CPU arg; async legacy events are normalized via `TrackCompressor`.

## `sources/perfetto/src/trace_processor/importers/json/json_trace_parser.h`
- Purpose: declares parser API for JSON and embedded systrace lines.
- Important symbols: `ParseJsonPacket`, `ParseSystraceLine`, `MaybeAddFlow`, internal `json::Iterator it_`.
- Dependencies: parser types, string pool/storage, systrace line/parser, JSON parser.
- Integration role: sink-side counterpart to `JsonTraceTokenizer`.
- Risks: class comment understates current coverage; implementation handles far more than begin/end events, so comment is stale and could mislead maintainers.

## `sources/perfetto/src/trace_processor/importers/json/json_trace_tokenizer.cc`
- Purpose: incremental tokenizer for Chrome-style JSON traces, top-level trace-event arrays, embedded `systemTraceEvents` strings, and legacy V8 CPU profile packets.
- Important symbols: low-level readers (`ReadOneJsonString`, `SkipOneJsonValue`, `ReadOneJsonKey`, `ReadOneSystemTraceLine`), `JsonSink`/`SystraceSink`/`V8Sink`, parse state machine (`TraceFormat`, `TracePosition`), `ParseTraceEventContents`, `ParseV8SampleEvent`.
- Dependencies: JSON parser, stats tracker, clock tracker, sorter streams, `JsonTraceParser`, `LegacyV8CpuProfileTracker`, systrace tokenizer, Murmur hash helpers.
- Integration role: importer front-end that buffers partial chunks, tokenizes without materializing the full JSON AST, and routes normalized events to parser streams.
- Risks: custom top-level parser is intentionally permissive but complex; partial-buffer correctness depends on `position_`/`offset_` invariants. Some invalid input is treated as recoverable stats increments; others are fatal. `buffer_` can grow until enough data arrives to finish a token/value.
- Study notes: timestamps are coerced from ints, doubles, or numeric strings into nanoseconds-by-1000 scaling; `id2` local/global async cookies are hashed with category to derive legacy async track ids.

## `sources/perfetto/src/trace_processor/importers/json/json_trace_tokenizer.h`
- Purpose: declares JSON tokenizer, visible helper enums/functions, and parse-state machine.
- Important symbols: `ReadKeyRes`, `ReadSystemLineRes`, `ReadOneJsonKey`, `ReadOneSystemTraceLine`, `TraceFormat`, `TracePosition`, parser/sorter members, `buffer_`.
- Dependencies: chunked reader, clock tracker, legacy V8 tracker, parser types, parser/tokenizer utilities.
- Integration role: main incremental ingestion object for JSON traces.
- Risks: `OnPushDataToSorter` only validates final state; it does not flush additional parsing beyond what incremental `Parse` already did, so callers must supply complete data before finalization.

## `sources/perfetto/src/trace_processor/importers/json/json_trace_tokenizer_unittest.cc`
- Purpose: unit tests for tokenizer helper routines that parse top-level keys and systrace lines.
- Important symbols: tests covering numeric/array/dict values, escaped keys, incomplete input, dictionary end, systrace line parsing and escaping.
- Dependencies: gtest/gmock and tokenizer helpers.
- Integration role: regression coverage for the hand-written incremental reader primitives, not full trace ingestion.
- Risks: no end-to-end tests for `JsonTraceTokenizer::Parse` state machine or V8/systemTrace integration are present here.

## `sources/perfetto/src/trace_processor/importers/memory_tracker/BUILD.gn`
- Purpose: build rules for memory graph processing library and its tests.
- Important symbols/configuration: `source_set("graph_processor")` and `perfetto_unittest_source_set("unittests")`.
- Dependencies: exported trace-processor importer interfaces plus base/ext-base; tests depend on gtest and local base.
- Integration role: packages graph-processing logic as a reusable importer-side library with dedicated unit coverage.
- Risks: only graph-related sources are included here; higher-level importer wiring is outside this subset.

## `sources/perfetto/src/trace_processor/importers/memory_tracker/graph.cc`
- Purpose: implements the global/process memory graph data structure, node/edge creation, path-based node insertion, and depth-first traversals.
- Important symbols: `GlobalNodeGraph`, nested `Process`, `Node`, `Edge`, `CreateGraphForProcess`, `AddNodeOwnershipEdge`, `Process::CreateNode/FindNode`, preorder/postorder iterators.
- Dependencies: public memory-tracker graph API, `base::SplitString`, STL containers.
- Integration role: foundational ownership/tree graph used by memory graph processing code to model per-process and shared allocator nodes plus ownership edges.
- Risks: `nodes_by_id_` uses `emplace` without visible duplicate handling, so repeated non-empty ids may keep the first mapping silently. `PostOrderIterator` comments mention cycle detection, but implementation only tracks path membership implicitly and does not report cycles explicitly.
- Study notes: path strings are split on `/` to auto-create intermediate nodes; traversal order visits process roots in reverse map order and appends shared-memory root last.
