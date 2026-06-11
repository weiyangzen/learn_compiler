## `sources/perfetto/src/trace_processor/importers/proto/track_event_module.cc`
Purpose: wires TrackEvent handling into the proto importer pipeline. The constructor registers `TracePacket` field numbers for range-of-interest, event, track, thread, and process descriptors, constructs a shared `TrackEventTracker`, and preloads descriptor sets for TrackEvent plus Chrome/Android/GPU extensions into `context->descriptor_pool_`.

Important symbols/configuration: `TokenizePacket` dispatches to `TrackEventTokenizer`; `ParseTracePacketData` dispatches descriptor parsing to `TrackEventParser` and treats `kTrackEventFieldNumber` here as a fatal misuse (`PERFETTO_DFATAL`). Integration role: tokenization and parse are split, with `ParseTrackEventData` separately invoked for already-extracted event payloads and `OnFirstPacketOnSequence` / `OnEventsFullyExtracted` forwarded to the tracker/parser. Risk/study note: legacy `ThreadDescriptor`/`ProcessDescriptor` paths are still kept for Chrome backcompat, so behavior spans both old and new descriptor schemes.

## `sources/perfetto/src/trace_processor/importers/proto/track_event_module.h`
Purpose: declares the `ProtoImporterModule` implementation for TrackEvent traces. It owns the three core collaborators: `TrackEventTracker`, `TrackEventTokenizer`, and `TrackEventParser`.

Important symbols: overrides `TokenizePacket`, `ParseTracePacketData`, `OnFirstPacketOnSequence`, and `OnEventsFullyExtracted`; adds `ParseTrackEventData` as a TrackEvent-specific parse entrypoint. Dependencies are explicit in includes: packet-sequence state, parser/tokenizer, parser types, and `TracePacket` pbzero. Study note: the header shows module boundaries cleanly; the shared tracker lifetime is central because tokenizer and parser both depend on the same descriptor/counter state.

## `sources/perfetto/src/trace_processor/importers/proto/track_event_parser.cc`
Purpose: converts tokenized TrackEvent payloads and descriptors into trace-processor entities: processes, threads, args, counters, and event rows. It also configures reflection-based argument parsing overrides for interned source locations, Android job names, and active-process metadata.

Important symbols/configuration: constructor interns a large set of `StringId` keys used as stable arg names; enables iterative `DebugAnnotation` parsing via `args_parser_.EnableDebugAnnotationParsing()`; loads `kReflectFields` into `reflect_fields_`. Descriptor parsing is split across `ParseTrackDescriptor`, `ParseProcessDescriptor`, `ParseThreadDescriptor`, and Chrome-specific helpers; event parsing goes through `TrackEventEventImporter(...).Import()` and enforces optional range-of-interest dropping via `context_->config.drop_track_event_data_before`. Dependencies: `ProcessTracker`, `MappingTracker`, `StatsTracker`, `ProtoToArgsParser`, stack-profile state, and interned-data decoders. Risks/study notes: `reflect_fields_` is manually curated and can drift from proto evolution; parser behavior depends heavily on sequence-scoped interned state and on external importer logic not shown here (`TrackEventEventImporter`).

## `sources/perfetto/src/trace_processor/importers/proto/track_event_parser.h`
Purpose: public surface for TrackEvent parsing after tokenization. It exposes descriptor/event parse methods and hides Chrome-specific and counter-specific helpers behind private methods.

Important symbols: `kReflectFields` is the hardcoded allowlist for reflection-imported TrackEvent fields; `friend class TrackEventEventImporter` indicates the detailed event importer reaches into parser internals. State held here includes `args_parser_`, many preinterned `StringId` keys, `ChromeStringLookup`, `reflect_fields_`, `ActiveChromeProcessesTracker`, and a lazily-created inline-callstack dummy mapping. Study note: most semantic richness in TrackEvent import is encoded as interned arg-key members on this class.

## `sources/perfetto/src/trace_processor/importers/proto/track_event_sequence_state.cc`
Purpose: only defines the virtual destructor for `TrackEventSequenceState`. Integration role is purely to give the custom-state type a translation unit.

Risk/study note: no logic here; all interesting semantics live in the header.

## `sources/perfetto/src/trace_processor/importers/proto/track_event_sequence_state.h`
Purpose: per-packet-sequence custom state for TrackEvent delta decoding. It stores running reference timestamps and per-counter incremental values, surviving `trace_packet_defaults` changes but clearing on packet loss.

Important symbols/configuration: `ClearOnPacketLoss()` returns `true`; `SetReferenceTimestamps` seeds wall/thread/instruction baselines from a descriptor; `IncrementAndGetTrackEventTimeNs`, `...ThreadTimeNs`, `...ThreadInstructionCount`, and `IncrementAndGetCounterValue` advance sequence-local state. Dependencies: `PacketSequenceStateGeneration::CustomState`, `FlatHashMap`, and logging checks. Risks/study notes: correctness assumes producers reestablish descriptor state after packet loss, and comments explicitly note that producer clock-id changes are only expected to be followed by re-emitted descriptors.

## `sources/perfetto/src/trace_processor/importers/proto/track_event_thread_descriptor.h`
Purpose: stores persistent pid/tid identity for a packet sequence outside resettable incremental state. This is meant to survive every transition, including `SEQ_INCREMENTAL_STATE_CLEARED`.

Important symbols: `Set` copies pid/tid from a `ThreadDescriptor::Decoder`, while `tid()` conditionally synthesizes a unique TID via `CreateSyntheticTid`. Integration role: this persistent identity is kept directly on `PacketSequenceStateGeneration` per the comments, complementing `TrackEventSequenceState`. Risk/study note: the file is header-only and simple, but the synthetic-TID toggle is semantically important for sandboxed Chrome threads.

## `sources/perfetto/src/trace_processor/importers/proto/track_event_tokenizer.cc`
Purpose: performs first-pass TrackEvent packet decoding, validation, timestamp/counter normalization, and event-stream emission. It also handles legacy V8 sample extraction from TrackEvent debug annotations.

Important symbols/configuration: `TokenizeTrackDescriptorPacket` reserves descriptor tracks with parent/order/merge/counter metadata; `TokenizeThreadDescriptor` seeds sequence state and persistent thread descriptor; `TokenizeTrackEventPacket` resolves timestamps from delta/absolute/packet timestamps, converts incremental counters via `TrackEventTracker`, populates `TrackEventData`, and pushes to `module_context_->track_event_stream`. Dependencies include `ClockTracker`, `ProcessTracker`, `TrackEventSequenceState`, `TrackEventTracker`, `TraceSorter`, and legacy V8 profile utilities. Risks/study notes: there is extensive error accounting via `ImportLogsTracker`; track event defaults and packet-sequence validity are critical, and malformed extra-counter UUID/value alignment short-circuits packet handling.

## `sources/perfetto/src/trace_processor/importers/proto/track_event_tokenizer.h`
Purpose: declares the tokenizer half of TrackEvent import. It exposes packet handlers for range-of-interest, descriptors, thread descriptors, and actual TrackEvents.

Important symbols: private helpers include `TokenizeThreadDescriptor`, templated `AddExtraCounterValues`, `TokenizeLegacySampleEvent`, and three error-recording helpers that annotate packets with offsets, UUIDs, or sequence IDs. State includes the shared context/tracker/module context, an embedded `LegacyV8CpuProfileTracker` plus sorter stream, and preinterned string IDs for common metadata. Study note: the header shows this class is responsible for both syntactic decoding and some semantic normalization, not just byte slicing.

## `sources/perfetto/src/trace_processor/importers/proto/track_event_tracker.cc`
Purpose: central track-resolution and track-interning engine for TrackEvent descriptors. It maps descriptor UUIDs to concrete thread/process/global tracks or merged-track factories, handles pid/tid namespace translation, synthetic TIDs, and incremental counter normalization.

Important symbols/configuration: blueprint constants define how thread/process/global slice and counter tracks are materialized, including merged-track dimensions. `ReserveDescriptorTrack` validates descriptor reuse; `ResolveDescriptorTrackImpl` resolves scope and detects pid/tid reuse; `InternDescriptorTrackImpl` creates concrete tracks or `TrackCompressor::TrackFactory` instances; `ConvertToAbsoluteCounterValue` applies unit multipliers and sequence-local incremental accumulation. Dependencies: `TrackTracker`, `TrackCompressor`, `ProcessTracker`, `ProcessTrackTranslationTable`, `ImportLogsTracker`, `TrackEventSequenceState`. Risks/study notes: track hierarchy validation is capped at 100 ancestors and rejects loops/missing parents; naming/backcompat rules are subtle, especially for default/root/non-root promotion and merge behavior.

## `sources/perfetto/src/trace_processor/importers/proto/track_event_tracker.h`
Purpose: declares the UUID-to-track state machine for descriptor-based TrackEvent import. It exposes APIs for reserving descriptor metadata, resolving scope, interning tracks for begin/end/instant/counter/legacy events, and converting counter values.

Important symbols: `DescriptorTrackReservation` captures parent UUID, pid/tid, naming, counter metadata, UI ordering, and sibling merge behavior; `ResolvedDescriptorTrack` encapsulates resolved scope plus `utid`/`upid` and root-ness. Internal state caches descriptor reservations/resolutions, pid/utid-to-UUID mappings for reuse detection, first-packet markers, and range-of-interest start. Study note: this header is the best high-level map of TrackEvent descriptor semantics and is worth reading before parser/tokenizer details.

## `sources/perfetto/src/trace_processor/importers/proto/translation_table_module.cc`
Purpose: imports translation tables from `TracePacket.translation_table` and loads them into deobfuscation/lookup helpers. It is tokenizer-only: packets are consumed immediately without a later parse stage.

Important symbols: `TokenizePacket` branches across Chrome histogram, Chrome user event, performance mark, slice-name, process-track-name, and Chrome study tables. Each `Parse*Rules` method iterates protobuf map-entry messages and forwards rules into `args_translation_table`, `slice_translation_table`, or `process_track_translation_table`. Risk/study note: only one translation-table subtype is handled per packet because of the `if/else if` chain.

## `sources/perfetto/src/trace_processor/importers/proto/translation_table_module.h`
Purpose: declares the translation-table importer module. It stores only a `TraceProcessorContext*` and private parse helpers for each translation-table subtype.

Dependencies: protozero field access, packet-sequence state, `ProtoImporterModule`, and full `TraceProcessorContext`. Study note: this module is intentionally narrow; all persistence lives in translation-table services on the context.

## `sources/perfetto/src/trace_processor/importers/proto/user_tracker.cc`
Purpose: maintains rows in the Android user list table keyed by `android_user_id`. It either updates an existing row’s `type` or inserts a new row and remembers its table ID.

Important symbols: `AddOrUpdateUser` uses `user_rows_` as an in-memory index over `mutable_user_list_table()`. Dependencies are minimal: `TraceStorage`, generated Android table types, and `TraceProcessorContext`. Risk/study note: only `type` is mutable here; any future per-user attributes would need explicit update logic.

## `sources/perfetto/src/trace_processor/importers/proto/user_tracker.h`
Purpose: declares the lightweight `UserTracker`. It exposes one mutator, `AddOrUpdateUser`, and internally caches `AndroidUserListTable::Id` per Android user ID.

Study note: this is a thin convenience layer over storage rather than a full importer module.

## `sources/perfetto/src/trace_processor/importers/proto/v8_module.cc`
Purpose: parser-side module for V8 code-load packets. It registers V8-related `TracePacket` fields but leaves tokenization as ignored, doing all work in `ParseTracePacketData`.

Important symbols/configuration: `ParseTracePacketData` dispatches JS/Internal/Wasm/RegExp code loads and code moves; `GetUtid` resolves execution thread from explicit `tid` or `TracePacketDefaults.v8_code_defaults.tid`, using an isolate-to-pid cache; `GetDefaultTid` increments `stats::v8_no_defaults` on missing defaults. Dependencies: `V8SequenceState`, `V8Tracker`, `ProcessTracker`, stats/storage tables. Risks/study notes: any V8 code packet without explicit TID and without defaults is silently dropped after stats accounting.

## `sources/perfetto/src/trace_processor/importers/proto/v8_module.h`
Purpose: declares the V8 importer module and its parsing helpers. The comments frame it as the owner of V8 isolate/code table population.

Important symbols: templated `GetUtid`, `GetDefaultTid`, per-packet parse helpers, `v8_tracker_`, and `isolate_to_pid_` cache. Study note: because `TokenizePacket` is a no-op, this module is parse-driven and depends on generic proto packet extraction elsewhere.

## `sources/perfetto/src/trace_processor/importers/proto/v8_sequence_state.cc`
Purpose: custom per-sequence interned-data cache for V8 entities. It lazily resolves isolate/script/function/name IIDs into trace-table IDs and caches the results.

Important symbols: `GetOrInsertIsolate`, `GetOrInsertJsFunction`, `GetOrInsertWasmScript`, `GetOrInsertJsScript`, and `GetOrInsertJsFunctionName`; all increment `stats::v8_intern_errors` on missing interned messages. Dependencies: `PacketSequenceStateGeneration`, `V8Tracker`, string encoding utilities, V8 table types. Risks/study notes: function-name decoding supports Latin-1 and UTF-16 LE/BE; failed intern lookups propagate as `std::nullopt`, causing higher-level event drops.

## `sources/perfetto/src/trace_processor/importers/proto/v8_sequence_state.h`
Purpose: declares the V8 custom sequence state. It inherits `PacketSequenceStateGeneration::CustomState` and specializes `CustomStateTraits` so it can be keyed by `V8Tracker`.

Important symbols: caches for isolates, JS scripts, Wasm scripts, JS functions, and JS function names. Study note: unlike TrackEvent sequence state, this state is about interned-object memoization rather than delta decoding.

## `sources/perfetto/src/trace_processor/importers/proto/v8_tracker.cc`
Purpose: owns durable V8 modeling: isolates, scripts, functions, code ranges, JIT caches, and code-load/move insertion into storage tables. It bridges V8 protobuf semantics onto generic JIT-tracking infrastructure.

Important symbols/configuration: helper functions normalize enum values to strings and classify JS code as interpreted/native. `InternIsolate` rejects isolates without code ranges; `GetIsolateCodeRanges` splits heap code from optional embedded blob; `CreateJitCaches`/`GetOrCreateSharedJitCaches` allocate `JitCache` objects; `AddJsCode`, `AddInternalCode`, `AddWasmCode`, `AddRegExpCode`, and `MoveCode` write tables and/or load code into caches. Dependencies: `JitTracker`, `MappingTracker`, `ProcessTracker`, encoding utils, V8/JIT tables. Risks/study notes: interpreted JS without native frames is stored as base64 bytecode only; shared-code-range validation uses `PERFETTO_CHECK`, so inconsistent repeated isolate metadata would hard-fail.

## `sources/perfetto/src/trace_processor/importers/proto/v8_tracker.h`
Purpose: declares the V8 stateful tracker. It exposes isolate/script/function interning plus code-load and move APIs.

Important symbols: `IsolateKey` hashes `(upid, isolate_id)`; `IsolateCodeRanges` and `SharedCodeRanges` model heap/embedded-blob code coverage; multiple indices memoize interned entities. Study note: this header shows V8’s design center is address-range ownership and JIT cache lookup, not just table insertion.

## `sources/perfetto/src/trace_processor/importers/proto/vulkan_memory_tracker.cc`
Purpose: preinterns human-readable enum strings for Vulkan memory events. Constructor fills three `std::vector<StringId>` tables for source, operation, and allocation scope.

Important symbols: `FindSourceString`, `FindOperationString`, and `FindAllocationScopeString` are array lookups by enum ordinal. Risk/study note: correctness assumes protobuf enum ordinals stay aligned with the hardcoded arrays.

## `sources/perfetto/src/trace_processor/importers/proto/vulkan_memory_tracker.h`
Purpose: declares helpers for Vulkan memory-event string handling plus interned-string lookup from packet-sequence state. The templated `GetInternedString<FieldId>` resolves `InternedString` messages and interns their bytes into storage.

Dependencies: packet-sequence state, trace storage/context, Vulkan-memory-event and profiling protos. Study note: enum-string lookup is local, while arbitrary per-sequence strings still come from protobuf intern tables.

## `sources/perfetto/src/trace_processor/importers/simpleperf_proto/BUILD.gn`
Purpose: GN build target for the simpleperf proto importer. `source_set("simpleperf_proto")` bundles parser/tokenizer/tracker headers and sources.

Important configuration: depends on Perfetto base/protozero/common trace infrastructure, simpleperf third-party protos, sorter/storage/types, generated tables, and `trace_blob_view_reader`. Study note: no dedicated tests are listed here, so verification likely happens indirectly or elsewhere.

## `sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_parser.cc`
Purpose: parser sink for timestamped simpleperf records emitted by the tokenizer. It currently handles samples, thread metadata, and leaves context-switch support as TODO.

Important symbols/configuration: sample parsing reverses simpleperf’s leaf-to-root callchain into Perfetto’s root-to-leaf depth convention, resolves `file_id` to a `DummyMemoryMapping`, optionally resolves symbol names from the tracker, interns frames/callsites via stack-profile infrastructure, and inserts `cpu_profile_stack_sample` rows. Thread records update thread/process identity and names. Risks/study notes: missing file mappings drop the whole sample with `stats::simpleperf_missing_file_mapping`; context-switch records are recognized but ignored, so scheduler coverage is incomplete.

## `sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_parser.h`
Purpose: declares the sorter sink and event payload for simpleperf import. `SimpleperfProtoEvent` carries a normalized timestamp and raw record blob.

Dependencies: `TraceBlobView`, `SimpleperfProtoTracker`, `TraceSorter`, and `TraceProcessorContext`. Study note: the parser consumes raw record bytes directly, so the tokenizer is intentionally lightweight beyond framing and metadata extraction.

## `sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_tokenizer.cc`
Purpose: chunked reader/tokenizer for the simpleperf proto file format. It validates a simple custom container (`"SIMPLEPERF"` magic, version, record sizes), extracts metadata records eagerly, timestamps data records, and sends them to the sorter.

Important symbols/configuration: state machine over `kExpectingMagic`, `kExpectingVersion`, `kExpectingRecordSize`, `kExpectingRecord`, `kFinished`; `ParseRecord` special-cases `file`, `meta_info`, and `lost` records in-tokenizer, while `sample`, `context_switch`, and `thread` records become `SimpleperfProtoEvent`s. Timestamps are converted from monotonic clock via `ClockTracker::ToTraceTime`, and thread records inherit `last_seen_timestamp_`. Risks/study notes: raw header parsing uses `reinterpret_cast` on byte buffers, which assumes host endianness/alignment compatible with file encoding; thread records before any timestamped record get timestamp 0.

## `sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_tokenizer.h`
Purpose: declares the simpleperf chunked tokenizer. It owns the byte reader, parser stream, parse state, last seen timestamp, and shared metadata tracker.

Important symbols: `Parse`, `OnPushDataToSorter`, no-op `OnEventsFullyExtracted`, and the four private parse-phase helpers. Study note: the header makes clear the tokenizer and parser share metadata through an in-memory `SimpleperfProtoTracker` instead of sequence state.

## `sources/perfetto/src/trace_processor/importers/simpleperf_proto/simpleperf_proto_tracker.h`
Purpose: shared metadata cache for simpleperf import. It stores file-to-symbol-table mappings, file-to-dummy-mapping pointers, and event types.

Important symbols: `AddSymbolTable`, `AddFileMapping`, `AddEventType`, plus lookup helpers returning `std::optional<StringId>` or raw `DummyMemoryMapping*`. Risks/study notes: the tracker is intentionally minimal and stores raw mapping pointers, so its lifetime must remain strictly coupled to tokenizer/parser usage.

## `sources/perfetto/src/trace_processor/importers/syscalls/BUILD.gn`
Purpose: GN build definitions for syscall import support. `source_set("full")` builds tracker code; `perfetto_unittest_source_set("unittests")` adds `syscall_tracker_unittest.cc`.

Important configuration: production deps include kernel syscall tables and common/storage/types layers; test deps add gtest/gmock. Study note: this target is small and self-contained compared with the proto importers.

## `sources/perfetto/src/trace_processor/importers/syscalls/syscall_tracker.cc`
Purpose: initializes architecture-specific syscall-number-to-name mappings. Constructor defaults to `Architecture::kUnknown`, then `SetArchitecture` populates `arch_syscall_to_string_id_` from `SyscallTable`.

Important symbols/configuration: special-cases `sys_write` and `sys_rt_sigreturn` string IDs for later behavioral quirks; unknown or missing names become synthetic `"sys_%zu"` labels. Risk/study note: the top-level TODO documents a real design limitation for 32-bit processes on 64-bit kernels because architecture is tracked globally, not per process.

## `sources/perfetto/src/trace_processor/importers/syscalls/syscall_tracker.h`
Purpose: runtime tracker that turns syscall enter/exit events into thread-track slices. It is a lazily-created `Destructible` owned off `TraceProcessorContext`.

Important symbols: `Enter` emits `Begin` or `Scoped` for `sys_rt_sigreturn`; `Exit` closes slices; `MaybeTruncateOngoingWriteSlice` forcibly ends `sys_write` slices and increments `stats::truncated_sys_write_duration`; `in_sys_write_` tracks open writes by `utid`. Dependencies: `EventTracker`, `SliceTracker`, `TrackTracker`, storage, context. Risks/study notes: `in_sys_write_` is a simple vector keyed by `utid`, so sparse/high `utid` values can resize it; architecture must be set correctly for names to match the incoming numbers.

## `sources/perfetto/src/trace_processor/importers/syscalls/syscall_tracker_unittest.cc`
Purpose: verifies basic syscall naming and slice behavior. It builds a minimal `TraceProcessorContext`, replaces `SliceTracker` with a mock, and checks interactions.

Important coverage: unknown syscall numbers produce synthetic names, `sys_rt_sigreturn` is emitted as `Scoped`, ARM64 and x86_64 mappings translate the right IDs to `sys_read`, and oversized syscall numbers are ignored. Study note: tests only cover naming/dispatch behavior, not `sys_write` truncation or the architecture-mismatch TODO.

## `sources/perfetto/src/trace_processor/importers/systrace/BUILD.gn`
Purpose: GN targets for systrace import. It splits lightweight line structure, parser, full tokenizer/trace parser, and unit tests.

Important configuration: `full` depends on regex support, sorter, common importer infrastructure, ftrace importer, and minimal storage; `unittests` target only lists `systrace_parser_unittest.cc`. Study note: the split target layout mirrors the pipeline stages: raw line, parsed line, then higher-level trace parsing.

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_line.h`
Purpose: POD-like container for one tokenized systrace line. It stores `ts`, `pid`, `cpu`, and raw strings for task, tgid, event name, and args.

Study note: `alignas(8)` on the struct suggests attention to packed storage/alignment, likely because many lines can be buffered.

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_line_parser.cc`
Purpose: converts a tokenized systrace line into semantic trace updates across many subsystems. It updates thread/process identity, parses key-value args, and dispatches on `event_name` to sched, binder, thermal, clock, workqueue, RSS, and systrace-print handlers.

Important symbols/configuration: constructor interns several common event/category keys. `ParseLine` handles `sched_switch` via `FtraceSchedEventTracker`, print/tracing mark lines via `SystraceParser`, `sched_waking`/blocked reason via `ThreadStateTracker`, counter-style events via `EventTracker` on specific track blueprints, binder events via `BinderTracker`, workqueue slices via `SliceTracker`, and `rss_stat` via `RssStatTracker`. Risks/study notes: argument parsing is naive split-on-space/split-on-`=` logic and can mis-handle values containing spaces or extra `=`; there is also an apparent bug in `rss_stat` where `curr` is only assigned when `opt_curr` is missing, which inverts the intended condition.

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_line_parser.h`
Purpose: declares the systrace semantic line parser. It stores context, an `RssStatTracker`, and several preinterned `StringId`s.

Dependencies: ftrace RSS stat tracker, systrace line model, and trace-processor context. Study note: the header exposes only `ParseLine`, so all event-specific branching stays in the `.cc`.

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_line_tokenizer.cc`
Purpose: regex-based tokenizer for one textual systrace line. It extracts task name, pid, optional tgid, CPU, timestamp, event name, and trailing args string.

Important symbols/configuration: constructor compiles a regex covering common systrace formats with optional TGID and IRQ-state fields; `Tokenize` uses prefix/suffix slicing around the regex match and converts the floating-point seconds timestamp to nanoseconds. Risks/study notes: the parser is intentionally tolerant but still regex-dependent, so malformed or unusual task names/formats may fail fast; timestamp conversion uses `double`, which can lose precision for very large values.

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_line_tokenizer.h`
Purpose: declares the line tokenizer wrapper around a compiled `base::Regex`. It exposes a single `Tokenize` method from raw text to `SystraceLine`.

Study note: this is the narrowest stage in the systrace pipeline and is purely syntactic, leaving all semantics to `SystraceLineParser`.
