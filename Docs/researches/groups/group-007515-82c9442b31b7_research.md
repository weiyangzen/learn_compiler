## `sources/perfetto/src/trace_processor/importers/proto/pixel_modem_parser.cc`
- Purpose: turns Pixel modem Pigweed-tokenized blobs into Perfetto slices plus structured args.
- Key symbols: `SplitUpModemString` parses a non-Pigweed key/value format using Unicode delimiters; ctor interns arg keys (`raw_template`, `token_id`, `token_id_hex`, `packet_ts`); `SetDatabase` installs the Pigweed detokenizer; `ParseEvent` detokenizes, extracts `domain`/`format`, and emits a scoped slice.
- Dependencies/integration: relies on `pigweed::PigweedDetokenizer`, `TraceProcessorContext`, `TrackTracker`, `SliceTracker`, `ArgsTracker`, and `TraceStorage`; uses a static `tracks::SliceBlueprint` to create per-domain `"pixel_modem_event"` tracks named `"Pixel Modem Events"` or `"Pixel Modem Events: <domain>"`.
- Risks/study notes: malformed modem strings are partially ignored rather than rejected; missing `format` falls back to the full detokenized string as slice name; Pigweed args are assumed numeric variants only (`int64_t`/`uint64_t`/`double`); arg names embed the token id, which is useful for debugging but can create many distinct interned strings.

## `sources/perfetto/src/trace_processor/importers/proto/pixel_modem_parser.h`
- Purpose: declares the small parser wrapper for Pixel modem events.
- Key symbols: `PixelModemParser`, `SetDatabase`, `ParseEvent`, stored `TraceProcessorContext*`, `pigweed::PigweedDetokenizer`, and four interned `StringId` fields for common args.
- Dependencies/integration: ties modem parsing to trace-processor storage and sequence-independent event emission; no ownership of `context_`, so lifecycle is external.
- Risks/study notes: the interface is intentionally thin; correctness depends on callers setting the database before parsing real events.

## `sources/perfetto/src/trace_processor/importers/proto/profile_module.cc`
- Purpose: main proto importer module for profiling data: streaming CPU profiles, `perf_sample`, heap/profile packets, module symbols, and smaps.
- Key symbols: `AddCounterSet`; constructor `RegisterForField(...)`; `TokenizeStreamingProfilePacket` resolves root timestamps early and forwards whole packets through the sorter; `ParseStreamingProfilePacket`, `ParsePerfSample`, `ParseProfilePacket`, `ParseModuleSymbols`, `ParseSmapsPacket`, `OnEventsFullyExtracted`.
- Dependencies/integration: deeply connected to `ClockTracker`, `ProcessTracker`, `StackProfileSequenceState`, `ProfilePacketSequenceState`, `PerfSampleTracker`, `MappingTracker`, `ArgsTranslationTable`, `StatsTracker`, and profiler tables. This is the bridge from trace packet proto payloads into storage rows such as `cpu_profile_stack_sample`, `perf_sample`, `perf_counter_set`, heap allocation, symbol, and smaps tables.
- Risks: tokenization/parsing timestamp split is subtle and sequence-state-sensitive; missing or invalid interned callstacks/mappings increment stats and often drop data; `ParseModuleSymbols` only annotates frames if mappings and addresses line up; heap-profile handling has many producer-compatibility branches (`self_max`, sampling interval proxy, buffer-corruption stats).
- Study notes: this file is the profiling ingestion hub; to understand behavior, trace one path at a time: streaming samples, perf counters, then heap dumps.

## `sources/perfetto/src/trace_processor/importers/proto/profile_module.h`
- Purpose: declares `ProfileModule` as a `ProtoImporterModule` specialization for profiling packets.
- Key symbols: overridden `TokenizePacket`, `ParseTracePacketData`, `OnEventsFullyExtracted`; private helpers split by profiling domain; member `PerfSampleTracker perf_sample_tracker_`.
- Dependencies/integration: module plugs into the generic proto-importer dispatch layer and depends on `PacketSequenceStateGeneration` for per-sequence state.
- Risks/study notes: header usefully documents the division between chrome stack sampling, perf-event sampling, and heap profiling.

## `sources/perfetto/src/trace_processor/importers/proto/profile_packet_sequence_state.cc`
- Purpose: stores per-sequence compatibility state for older heap/profile packets and commits allocation deltas into normalized storage.
- Key symbols: `SetProfilePacketIndex` detects missing packets; `AddString`/`AddMapping`/`AddFrame`/`AddCallstack` rebuild local interned objects; `StoreAllocation`, `CommitAllocations`, `FinalizeProfile`; core allocation logic lives in `AddAllocation`; `FindOrInsertCallstack` falls back to shared `StackProfileSequenceState`.
- Dependencies/integration: uses `MappingTracker`, `StackProfileTracker`, `ProcessTracker`, `StatsTracker`, `TraceStorage`, and `BuildId`; it converts legacy per-packet interned heap-profile data into global mappings/frames/callsites and heap allocation table deltas.
- Risks: state reset timing matters because `FinalizeProfile` clears local maps; allocation correction logic is nontrivial and compensates for stack garbage collection/reuse; malformed monotonicity causes indexed `heapprofd_malformed_packet` stats and dropped rows; ART heap is special-cased to suppress free rows.
- Study notes: the important invariant is that storage keeps deltas, while producers often send cumulative snapshots.

## `sources/perfetto/src/trace_processor/importers/proto/profile_packet_sequence_state.h`
- Purpose: declares the sequence-local heap/profile compatibility state and its data model.
- Key symbols: source-ID typedefs; `SourceMapping`, `SourceFrame`, `SourceCallstack`, `SourceAllocation`; private `SourceAllocationIndex` hash key; caches for `strings_`, `mappings_`, `frames_`, `callstacks_`; correction maps `seen_callstacks_`, `alloc_correction_`, `free_correction_`.
- Dependencies/integration: inherits `PacketSequenceStateGeneration::CustomState`, so instances are attached to packet-sequence generations rather than global parser state.
- Risks/study notes: comments explain a key backward-compatibility detail: old Android Q profile packets “interned” mappings/frames/callstacks locally instead of using shared `InternedData`.

## `sources/perfetto/src/trace_processor/importers/proto/profile_packet_sequence_state_unittest.cc`
- Purpose: validates deduplication and correctness of mapping/frame/callstack reconstruction for sequence-local profile state.
- Key symbols: `HeapProfileTrackerDupTest` fixture, helper methods `InsertMapping`/`InsertFrame`/`InsertCallsite`, tests `Mapping`, `Frame`, `Callstack`, `SourceMappingPath`, and `Functional`; helper `FindCallstack`.
- Dependencies/integration: instantiates real `TraceStorage`, `MachineTracker`, `MappingTracker`, `StackProfileTracker`, and `PacketSequenceStateGeneration`, so tests exercise real interning/dedup paths rather than mocks.
- Risks/study notes: coverage is strongest around dedup and mapping-path construction; it does not directly exercise malformed allocation correction paths from `AddAllocation`.

## `sources/perfetto/src/trace_processor/importers/proto/profile_packet_utils.cc`
- Purpose: implements path normalization for profile mappings.
- Key symbols: `ProfilePacketUtils::MakeMappingName`.
- Dependencies/integration: depends only on `base::StartsWith`; used by sequence-state code when converting mapping path components into a canonical mapping name.
- Risks/study notes: behavior is intentionally minimal; it prepends `/` for each component, then strips one slash only for the “single full path already absolute” case (`"//..."`).

## `sources/perfetto/src/trace_processor/importers/proto/profile_packet_utils.h`
- Purpose: inline helpers for converting profiling proto decoders into internal source structs and stringifying profiling enums.
- Key symbols: `MakeSourceMapping`, `MakeSourceFrame`, `MakeSourceCallstack`, `StringifyCpuMode`, `StringifyStackUnwindError`, plus declaration of `MakeMappingName`.
- Dependencies/integration: shared utility layer between parser/module code and `ProfilePacketSequenceState`; converts pbzero decoder fields directly into internal structs without validation.
- Risks/study notes: enum stringifiers default to `"unknown"` if an unhandled serialized value appears; conversion helpers preserve proto IDs verbatim, so downstream validation remains essential.

## `sources/perfetto/src/trace_processor/importers/proto/proto_importer_module.cc`
- Purpose: implements the base module plumbing and generic per-CPU stream push helper.
- Key symbols: template `PushToStream`; default `ProtoImporterModule` virtual method bodies; `RegisterForField`; `ProtoImporterModuleContext::PushFtraceEvent`/`PushEtwEvent`/`PushInlineSchedSwitch`/`PushInlineSchedWaking`.
- Dependencies/integration: bridges modules to `TraceSorter::Stream` instances and grows per-CPU stream vectors lazily via factory callbacks.
- Risks/study notes: `PushToStream` resizes vectors up to `cpu + 1`, so very large sparse CPU ids could allocate many empty slots; base class defaults are intentionally no-op/ignored.

## `sources/perfetto/src/trace_processor/importers/proto/proto_importer_module.h`
- Purpose: defines the generic module API for proto trace import and the shared module-context object.
- Key symbols: `ModuleResult` tri-state (`Ignored`, `Handled`, `Error`), `ProtoImporterModule` lifecycle hooks (`TokenizePacket`, `ParseTracePacketData`, `ParseTraceConfig`, `OnEventsFullyExtracted`), and `ProtoImporterModuleContext` fields for module registry and sorter streams.
- Dependencies/integration: this is the dispatch contract used by `ProtoTraceReader`/`ProtoTraceParserImpl` and all specialized importer modules.
- Risks/study notes: dispatch semantics are important: once a module returns anything other than `Ignored` during tokenization, later modules are skipped for that packet; `OnEventsFullyExtracted` is phase-3 cleanup/finalization.

## `sources/perfetto/src/trace_processor/importers/proto/proto_trace_parser_impl.cc`
- Purpose: post-sort parser that routes trace packets to modules and handles fallback parsing for Chrome events and Perfetto metatrace.
- Key symbols: `ParseTracePacket` scans `modules_by_field` in field-number order and returns after the first matching field’s modules run; `ParseTrackEvent`, `ParseEtwEvent`, `ParseFtraceEvent`, `ParseInlineSchedSwitch`, `ParseInlineSchedWaking`; `ParseChromeEvents`; `ParseMetatraceEvent`; `GetMetatraceInternedString`.
- Dependencies/integration: central dispatcher over `ProtoImporterModuleContext`; fallback logic writes into `chrome_raw`, metadata, slice, counter, arg, and track tables using `ArgsTracker`, `MetadataTracker`, `TrackTracker`, `SliceTracker`, `EventTracker`, and `ProcessTracker`.
- Risks: `ParseTracePacket` returns after handling the first registered field, so multi-feature packets depend on module registration/field layout choices; Chrome metadata names are untrusted and copied into heap strings for safety; metatrace arg-array handling relies on stable sort and synthesized keys.
- Study notes: understand this file as the phase-2 orchestration point after tokenization/sorting; module-based parsing takes precedence over the built-in Chrome/metatrace fallbacks.

## `sources/perfetto/src/trace_processor/importers/proto/proto_trace_parser_impl.h`
- Purpose: declares the concrete parser entrypoints used by the sorter to emit parsed events.
- Key symbols: `ParseTracePacket`, `ParseTrackEvent`, `ParseEtwEvent`, `ParseFtraceEvent`, `ParseInlineSchedSwitch`, `ParseInlineSchedWaking`; private Chrome/metatrace helpers; cached interned string ids and `metatrace_interned_strings_`.
- Dependencies/integration: couples global parse context with module context; stores interned ids for raw Chrome event names and a fallback missing-metatrace string.
- Risks/study notes: small header, but it reveals the parser’s split between module dispatch and hardcoded packet families.

## `sources/perfetto/src/trace_processor/importers/proto/proto_trace_parser_impl_unittest.cc`
- Purpose: broad integration-style test suite for proto parsing, dispatch, timestamps, track events, profiling, Chrome metadata/raw events, UUID/config import, package lists, and perf counters.
- Key symbols: `ProtoTraceParserTest` fixture builds a near-real `TraceProcessorContext` and `ProtoTraceReader`; mocks `EventTracker`, `ProcessTracker`, and `FtraceSchedEventTracker`; helper `Tokenize()` drives parse, sort flush, and `OnEventsFullyExtracted`.
- Dependencies/integration: exercises the whole importer stack including additional modules, sorter ordering, clock synchronization, storage tables, args lookup, and profiling flows; many tests verify storage rows, arg contents, and mocked side effects.
- Risks/study notes: this is the best map of intended behavior and edge cases visible here: incremental-state invalidation, delayed clock snapshots, raw-table fallback for unsupported legacy track-event phases, streaming profile timestamp translation, and multi-counter perf samples.
