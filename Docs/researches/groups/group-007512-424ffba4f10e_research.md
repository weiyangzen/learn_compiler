## `sources/perfetto/src/trace_processor/importers/perf/record_parser.cc`
- Purpose: main `perf.data` record dispatcher for trace-processor perf import; routes `PERF_RECORD_*` payloads into sample, mmap, comm, and itrace handling, then writes normalized rows/mappings/counters into storage.
- Key symbols: `BuildCreateMappingParams` hardcodes `start_offset=0` and `load_bias=0`; `IsInKernel` maps profiling CPU modes; `ParseRecord` switches on `record.header.type`; `InternSample` validates required sample fields, updates threads, interns callchains, updates counters, and inserts into `perf_sample_table`.
- Dependencies/integration: heavy use of `TraceProcessorContext` services (`process_tracker`, `mapping_tracker`, `stack_profile_tracker`, `stats_tracker`, storage tables), `PerfTracker` for memory mappings, `Sample` parser, and `PerfEventAttr` counters.
- Risks/study notes: unknown record types increment stats and skip; AUX/AUXTRACE are expected to be handled before parsing and fatal here; missing mappings fall back to per-process dummy mappings, which preserves data but weakens symbolization; PC adjustment uses `ip-1` heuristic for non-leaf frames.

## `sources/perfetto/src/trace_processor/importers/perf/record_parser.h`
- Purpose: declares `RecordParser` as a `TraceSorter::Sink<Record, RecordParser>`, defining the perf importer’s sorted-record parsing surface.
- Key API: public `Parse(int64_t, Record)` entrypoint; private helpers for individual record kinds, callchain interning, counter updates, UPID lookup, and dummy mapping allocation.
- State/dependencies: stores raw pointers to `TraceProcessorContext`, `PerfTracker`, `MappingTracker`, plus a `FlatHashMap<UniquePid, DummyMemoryMapping*>` cache.
- Study notes: header makes separation clear between decoding (`Sample::Parse`, mmap parsers) and storage-side normalization (`InternSample`, `InternCallchain`).

## `sources/perfetto/src/trace_processor/importers/perf/sample.cc`
- Purpose: decodes `PERF_RECORD_SAMPLE` payloads according to `PerfEventAttr::sample_type()` and `read_format()`.
- Key symbols: `ParseSampleRead`/`ParseSampleReadGroup` handle `PERF_SAMPLE_READ`; `PerfCallchainContextToCpuMode` and `ParseSampleCallchain` translate callchain context markers into per-frame CPU modes; `Sample::Parse` reads optional fields in perf-defined order and reconciles `IDENTIFIER` vs `ID`.
- Dependencies/integration: uses `Reader`, perf event bit constants, `PerfEventAttr`, `PerfInvocation`, and profiling proto CPU mode enums.
- Risks/study notes: parser assumes field ordering exactly matches kernel perf ABI; callchain context markers mutate current CPU mode state mid-stream; empty `PERF_SAMPLE_READ` is treated as an error instead of silently ignored.

## `sources/perfetto/src/trace_processor/importers/perf/sample.h`
- Purpose: POD-style decoded representation of one perf sample before storage interning.
- Key fields: transport/context (`trace_ts`, `cpu_mode`, `perf_invocation`, `attr`), scalar sample fields (`ip`, `pid_tid`, `time`, `cpu`, `period`, etc.), plus `read_groups` and `callchain`.
- Integration role: `RecordParser` consumes this struct after `Parse`; `Frame`, `PidTid`, and `ReadGroup` make later logic independent of raw binary layout.
- Study notes: optional-heavy layout mirrors the fact that perf sample fields are presence-bit driven.

## `sources/perfetto/src/trace_processor/importers/perf/sample_id.cc`
- Purpose: parses trailing `sample_id` trailers attached to non-sample perf records when `sample_id_all` is enabled.
- Key symbols: `ParseFromRecord` skips to the trailer at the end of `record.payload`; `ReadFrom` decodes only the subset of sample-type fields allowed in sample IDs.
- Dependencies/integration: depends on `Record`, `PerfEventAttr::sample_id_size/sample_type`, and `Reader`.
- Risks/study notes: `PERF_SAMPLE_IDENTIFIER` overwrites `id_`; malformed size vs payload is detected early; this logic is ABI-sensitive because it relies on perf’s fixed trailer ordering.

## `sources/perfetto/src/trace_processor/importers/perf/sample_id.h`
- Purpose: lightweight accessor wrapper around parsed sample-id trailer state.
- Key API: `ParseFromRecord`, `ReadFrom`, getters returning `std::optional<>`, and `set_cpu` for patching CPU presence/value.
- State: stores decoded scalars plus `sample_type_` bitmask to decide which getters are valid.
- Study notes: header exposes the invariant that presence is tracked by bitmask, not by per-field optionals.

## `sources/perfetto/src/trace_processor/importers/perf/spe.h`
- Purpose: constants, enums, and bitfield helpers for parsing Arm SPE packets/headers.
- Key symbols: packet/index enums (`AddressIndex`, `CounterIndex`, `DataSource`, `ExceptionLevel`), `ShortHeader`/`ExtendedHeader` decoders, `ToEnum`, packet payload helpers, and typed payload views like `InstructionVirtualAddress`.
- Dependencies/integration: pure parsing utility layer used by SPE tokenizer/parser; ties directly to SPE binary packet format.
- Risks/study notes: invalid enum values collapse to `kUnknown`; `GetPayloadSize` derives size from header bits and is central to safe stream walking; this file is effectively ABI documentation for SPE support.

## `sources/perfetto/src/trace_processor/importers/perf/spe_record_parser.cc`
- Purpose: parses one already-delimited SPE record into a `spe_record_table` row and resolves instruction addresses to frames when possible.
- Key symbols: cached `ToString`/`ToStringId` helpers; `Parse` loops over packet stream, filling `inflight_row_`; packet readers populate instruction/data addresses, latencies, operation, data source, and thread context.
- Dependencies/integration: uses `MappingTracker`, `ProcessTracker`, `TraceStorage`, and dummy mappings for unresolved frames; inserted rows land in `tables::SpeRecordTable`.
- Risks/study notes: only EL0 and EL1 instruction addresses are symbolized; records without instruction address still insert partial rows; unresolved mappings fall back to a single `"spe_dummy"` mapping, which preserves row completeness but loses provenance.

## `sources/perfetto/src/trace_processor/importers/perf/spe_record_parser.h`
- Purpose: declares `SpeRecordParserImpl` as sorted-record consumer for SPE records.
- Key structures: `CachedStringIdArray` memoizes enum-to-`StringId` internings; `InflightSpeRecord` stores only the parsed instruction address; `OperationName` normalizes operation classes to a smaller storage enum.
- State/dependencies: owns a `Reader`, current row/record state, cached string arrays, and optional dummy mapping.
- Study notes: design shows a two-level parser split: tokenizer delimits records, parser interprets packets and symbolization.

## `sources/perfetto/src/trace_processor/importers/perf/spe_tokenizer.cc`
- Purpose: tokenizes AUX SPE byte streams into individual SPE records, timestamps them, and feeds them into the sorter backed by `SpeRecordParserImpl`.
- Key symbols: inner `SpeStream` derives from `AuxDataStream`; `ProcessRecord` scans buffered bytes until end/timestamp packets; `Emit` derives perf time from timestamp cycles or `AuxRecord::sample_id`, then converts to trace time.
- Dependencies/integration: depends on AUX infrastructure (`AuxStream`, `AuxRecord`, `ItraceStartRecord`), `ClockTracker`, `StatsTracker`, and trace sorter.
- Risks/study notes: loss or itrace-start clears buffered partial records; records without timestamp fall back to `max_timestamp()` if no sample-id time exists; tokenizer trusts prior validation for record structural safety.

## `sources/perfetto/src/trace_processor/importers/perf/spe_tokenizer.h`
- Purpose: declares `SpeTokenizer`, the AUX-data tokenizer factory for SPE traces.
- Key API: static `Create`, `InitializeAuxDataStream`, and `OnEventsFullyExtracted`.
- State: stores `TraceProcessorContext*` and owned `AuxDataStream` instances.
- Study notes: header is minimal because most stateful logic lives inside the private `SpeStream` implementation in `.cc`.

## `sources/perfetto/src/trace_processor/importers/perf/time_conv_record.h`
- Purpose: embeds perf time-conversion parameters and exposes `ConvertTscToPerfTime`.
- Key logic: applies `cap_user_time_short` masking, then computes `time_zero + quot*time_mult + ((rem*time_mult)>>time_shift)`.
- Integration role: used wherever AUX timestamp cycles must be converted into perf clock time.
- Risks/study notes: arithmetic is low-level and ABI-bound to perf’s time conversion record layout; no overflow checks are present.

## `sources/perfetto/src/trace_processor/importers/perf/util.h`
- Purpose: tiny integral `SafeCast` helper.
- Key logic: performs cast, then verifies round-trip equality and sign preservation.
- Integration role: generic utility for perf importer code needing safe narrowing/widening.
- Risks/study notes: constrained to integral types only; does not guard against UB outside normal integral conversions but catches truncation/sign flips after cast.

## `sources/perfetto/src/trace_processor/importers/perf_text/BUILD.gn`
- Purpose: GN build definition for perf-text importer pieces.
- Key targets: `perf_text` source set bundles tokenizer/parser; `perf_text_event` exposes event struct; `perf_text_sample_line_parser` isolates line parsing logic.
- Dependencies: sorter, storage, tables, types, `trace_blob_view_reader`, common importer utilities, and minimal profiling proto.
- Study notes: target split mirrors pipeline stages and keeps pure parsing reusable/testable.

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_event.h`
- Purpose: defines the event object passed from tokenizer to sorter/parser for perf text stack samples.
- Key fields: optional `comm`, `tid`, optional `pid`, and resolved `callsite_id`.
- Integration role: compact carrier between `PerfTextTraceTokenizer` and `PerfTextTraceParser`.
- Study notes: `alignas(8)` suggests attention to sorter/storage friendliness, though no behavior is attached.

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_sample_line_parser.cc`
- Purpose: parses the first line of a `perf script`/`simpleperf` text sample and detects whether an input looks like perf text format.
- Key symbols: `FindTsAtEnd` heuristically finds `seconds.microseconds` at end of metadata prefix; `ParseSampleLine` extracts `comm`, optional `[cpu]`, `pid/tid` or `tid`, and converts timestamp to ns.
- Dependencies/integration: uses base string utilities only; tokenizer relies on this for both detection and sample header parsing.
- Risks/study notes: parsing is heuristic and format-sensitive; configurable perf script output may still break assumptions; tabs are normalized to double spaces to smooth perf vs simpleperf differences.

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_sample_line_parser.h`
- Purpose: declares parsed `SampleLine` shape and helpers for line parsing / format sniffing.
- Key API: `ParseSampleLine(std::string_view)` and `IsPerfTextFormatTrace(const uint8_t*, size_t)`.
- Integration role: boundary between raw text scanning and higher-level tokenization.
- Study notes: timestamp is already normalized to `int64_t` ns here, so downstream code stays clock-focused rather than string-focused.

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_trace_parser.cc`
- Purpose: final parser stage for perf text events; inserts CPU profile stack samples into storage.
- Key logic: resolves/update thread identity, optionally updates thread/process name from `comm`, and inserts into `cpu_profile_stack_sample_table`.
- Dependencies/integration: uses `ProcessTracker`, storage tables, and sorter sink API.
- Risks/study notes: parser assumes callsite resolution already happened in tokenizer; if `pid` is absent it only creates thread-level identity.

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_trace_parser.h`
- Purpose: declares `PerfTextTraceParser` sorter sink.
- Key API: constructor and `Parse(int64_t, PerfTextEvent)`.
- State: only stores `TraceProcessorContext*`.
- Study notes: intentionally thin; all format-specific complexity lives in tokenizer.

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_trace_tokenizer.cc`
- Purpose: chunked reader for text-based perf stack dumps; parses sample blocks, interns dummy mappings/frames, builds callsites, and pushes `PerfTextEvent`s into sorter time order.
- Key symbols: buffered newline iteration via `TraceBlobViewReader`; frame parsing expects `symbol ... (mapping)` lines; per-mapping `DummyMemoryMapping` cache; timestamp conversion uses monotonic machine clock.
- Dependencies/integration: uses sample-line parser, `MappingTracker`, `StackProfileTracker`, `ClockTracker`, storage interned strings, and stats.
- Risks/study notes: any malformed sample header or frame line returns error immediately; unresolved/absent frames drop sample with a stat; frames are based on dummy mappings and symbol strings only, so no real address provenance exists.

## `sources/perfetto/src/trace_processor/importers/perf_text/perf_text_trace_tokenizer.h`
- Purpose: declares chunked tokenizer for perf text traces.
- Key state: buffered reader, mapping-name to dummy-mapping cache, and sorter stream of `PerfTextEvent`.
- Integration role: front door for text traces before sorter/parser stages.
- Study notes: `OnPushDataToSorter` is a no-op because tokenization pushes to sorter incrementally during `Parse`.

## `sources/perfetto/src/trace_processor/importers/pprof/BUILD.gn`
- Purpose: GN target for pprof importer.
- Key target: single `pprof` source set with `pprof_trace_reader.{cc,h}`.
- Dependencies: pprof zero-copy proto definitions, protozero, common importer/mapping/stack/profile infrastructure, tables/types/storage, and build-id utility.
- Study notes: build is intentionally narrow; pprof import path is standalone compared with broader proto/perf importers.

## `sources/perfetto/src/trace_processor/importers/pprof/pprof_trace_reader.cc`
- Purpose: buffers a whole pprof profile proto, then converts mappings, functions, locations, symbols, sample types, and samples into Perfetto aggregate-profile tables.
- Key symbols: constructor interns stable fallback strings; `OnPushDataToSorter` is the real parse trigger; `ParseProfile` walks pprof sections in dependency order: string table, mappings, functions, locations/frames/symbols, sample types, then samples/callsites.
- Dependencies/integration: uses pprof pbzero decoders, `MappingTracker`, `StackProfileTracker`, storage tables (`symbol`, `aggregate_profile`, `aggregate_sample`, frame tables), and `BuildId`.
- Risks/study notes: entire file is buffered before parse; missing mappings create fresh dummy mappings per unresolved location; relative-PC derivation subtracts mapping start when possible but does not use richer pprof normalization fields; sample location order is reversed because pprof stores leaf first.

## `sources/perfetto/src/trace_processor/importers/pprof/pprof_trace_reader.h`
- Purpose: declares `PprofTraceReader` as a `ChunkedTraceReader` specialized for whole-file pprof ingestion.
- Key API: `Parse`, `OnPushDataToSorter`, and private `ParseProfile`.
- State: raw byte buffer, `parsed_any_data_` guard, and pre-interned fallback `StringId`s.
- Study notes: unlike streaming importers, this reader is intentionally whole-buffer/idempotent.

## `sources/perfetto/src/trace_processor/importers/primes/BUILD.gn`
- Purpose: GN target for Primes trace tokenizer/parser.
- Key target: `primes` source set with tokenizer/parser pair.
- Dependencies: primes proto `cpp` and `zero`, common importer infra, sorter/storage/types, and trace blob reader.
- Study notes: separate target indicates Primes ingestion is an optional importer path, not folded into general proto importer here.

## `sources/perfetto/src/trace_processor/importers/primes/primes_trace_parser.cc`
- Purpose: parses Primes `TraceEdge` messages into slices and flows representing executor activity and causal relationships.
- Key symbols: executor track compressor blueprint keyed by `executor_id`; `HandleSliceBegin`, `HandleSliceEnd`, `HandleMark`, and `HandleFlows`; `edge_to_executor_map_` preserves executor lineage by edge id.
- Dependencies/integration: uses `TrackCompressor`, `SliceTracker`, `FlowTracker`, `ImportLogsTracker`, and primes pbzero decoders.
- Risks/study notes: many errors are soft and recorded via stats/import logs; marks must resolve executor via parent edge; edge IDs are reused as flow IDs and slice pairing cookies, so malformed/reused IDs can corrupt linkage.

## `sources/perfetto/src/trace_processor/importers/primes/primes_trace_parser.h`
- Purpose: declares Primes sorter sink and its executor-edge bookkeeping.
- Key API/state: `Parse` entrypoint plus private handlers; stores `edge_to_executor_map_` and interned arg keys for error reporting.
- Integration role: companion to tokenizer, consuming one `TraceEdge` blob at a time.
- Study notes: header exposes that parser is stateful across edges, not stateless per message.

## `sources/perfetto/src/trace_processor/importers/primes/primes_trace_tokenizer.cc`
- Purpose: buffers an entire Primes trace proto, extracts trace start time, computes absolute edge timestamps from offsets, and pushes per-edge blobs into sorter.
- Key symbols: `ToNanos`, `trace_file_clock_`, `OnPushDataToSorter` whole-buffer decode of `primespb::Trace`, per-edge `TraceBlobView` slicing, clock conversion via `ClockTracker`.
- Dependencies/integration: depends on `TraceBlobViewReader`, primes pbzero decoders, sorter stream, and import logs for malformed timestamps.
- Risks/study notes: requires `start_time`; missing `trace_start_offset` only logs and skips edge; tokenizer does not clear reader after push in visible code, so idempotency/lifecycle relies on surrounding reader semantics.

## `sources/perfetto/src/trace_processor/importers/primes/primes_trace_tokenizer.h`
- Purpose: declares whole-trace tokenizer for Primes.
- Key state: buffered reader, `TraceProcessorContext*`, trace-file clock id, and sorter stream.
- Integration role: chunked reader front-end feeding `PrimesTraceParser`.
- Study notes: comment makes design explicit: tokenize by buffering full proto then emit contained `TraceEdge` submessages.

## `sources/perfetto/src/trace_processor/importers/proto/BUILD.gn`
- Purpose: central GN build graph for proto importer modules, split into `minimal`, `full`, module base APIs, generated descriptor helpers, and unittests.
- Key configuration: `minimal` includes core packet/tokenizer/profile/track-event infrastructure; `full` layers Android/system/V8/graphics/etc.; several `perfetto_cc_proto_descriptor` targets embed descriptor sets; `proto_importer_module` and `packet_sequence_state_generation_hdr` provide shared module API/state.
- Dependencies: extensive protozero/protobuf targets, storage/sorter/util/common importers, gzip/json helpers, and optional ETW/ftrace/full subsystems.
- Risks/study notes: build layering matters; modules in `full` assume `minimal`; descriptor embedding is crucial for content analysis and dynamic proto parsing.

## `sources/perfetto/src/trace_processor/importers/proto/active_chrome_processes_tracker.cc`
- Purpose: infers Chrome process data loss by comparing active-process metadata timestamps with process descriptor timestamps.
- Key logic: `AddActiveProcessMetadata` records per-process and global reset moments; `GetProcessesWithDataLoss` looks for matching descriptors within ±200 ms windows; `OnEventsFullyExtracted` writes results to `experimental_missing_chrome_processes_table`.
- Dependencies/integration: uses storage table insertion and process IDs only; no direct parsing here.
- Risks/study notes: heuristic window is hardcoded and documented as approximate; last-loss tracking can only infer reliability boundaries from visible metadata cadence.

## `sources/perfetto/src/trace_processor/importers/proto/active_chrome_processes_tracker.h`
- Purpose: declares tracker state and exported result type `ProcessWithDataLoss`.
- Key API: add metadata, add process descriptors, compute data-loss list, finalize into storage.
- State: per-process sets of metadata/descriptor timestamps plus global metadata timestamps.
- Study notes: structure reveals algorithm is purely timestamp/set based, not packet-sequence based.

## `sources/perfetto/src/trace_processor/importers/proto/active_chrome_processes_tracker_unittest.cc`
- Purpose: unit-tests the data-loss heuristic for Chrome active process tracking.
- Coverage: no metadata/descriptors, no descriptors, inexact match at threshold, too-large timestamp diff, extra descriptors, and terminated-process behavior.
- Dependencies/integration: uses gtest/gmock and local equality operator for `ProcessWithDataLoss`.
- Study notes: tests document the intended ±200 ms matching rule and the “terminated process becomes reliable after next snapshot” behavior.

## `sources/perfetto/src/trace_processor/importers/proto/additional_modules.cc`
- Purpose: registers the non-minimal proto importer modules and special ftrace/ETW module pointers.
- Key logic: loads trace descriptor set into `descriptor_pool_`, instantiates module objects in `module_context->modules`, assigns `ftrace_module`/`etw_module`, and optionally enables `ProtoContentAnalyzer`.
- Dependencies/integration: hardwired dependency injection point between importer framework and feature modules.
- Risks/study notes: registration order matters for availability and descriptor pool readiness; modules are heap-allocated and owned by `module_context`.

## `sources/perfetto/src/trace_processor/importers/proto/additional_modules.h`
- Purpose: declares `RegisterAdditionalModules`.
- Integration role: public hook for wiring full proto-importer module set into a `TraceProcessorContext`.
- Study notes: intentionally tiny, but this function is a high-leverage extension point.

## `sources/perfetto/src/trace_processor/importers/proto/android_camera_event_module.cc`
- Purpose: proto importer module for `AndroidCameraFrameEvent`; sorts by request-start timestamp and emits scoped camera-frame slices.
- Key symbols: registers `TracePacket::kAndroidCameraFrameEventFieldNumber`; tokenizer pushes packet keyed by `request_processing_started_ns`; parser builds camera-specific compressed tracks and inserts slices named `Frame N`.
- Dependencies/integration: uses `ProtoImporterModule`, `TrackCompressor`, `SliceTracker`, `TracePacketData`, and Android camera proto.
- Risks/study notes: duration is computed as `responses_all_sent_ns - request_processing_started_ns` with no visible validation for negative/overflow cases.

## `sources/perfetto/src/trace_processor/importers/proto/android_camera_event_module.h`
- Purpose: declares Android camera proto module interface.
- Key API: `TokenizePacket`, `ParseTracePacketData`, and private `InsertCameraFrameSlice`.
- State: stores `TraceProcessorContext*`.
- Study notes: tokenization and parsing are intentionally separated because packet timestamp source differs from enclosing trace packet timestamp.

## `sources/perfetto/src/trace_processor/importers/proto/android_cpu_per_uid_module.cc`
- Purpose: imports per-UID CPU usage counters, reconstructs cumulative values across incremental packets, and materializes both per-UID and aggregate system/app totals.
- Key symbols: `MakeKey(uid, cluster)`, counter track blueprints, `ParseTracePacketData`, `ComputeTotals`, `UpdateCounter`, `UpdateTotals`, `OnEventsFullyExtracted` final track-table population.
- Dependencies/integration: relies on per-sequence `AndroidCpuPerUidState`, `EventTracker`, `TrackTracker`, and Android CPU-per-UID tables.
- Risks/study notes: parser assumes `uid()` and `total_time_ms()` streams align by cluster count; absent UIDs in a packet are held constant; totals classify system vs app by `uid % 100000 < 10000`, which is domain-specific logic embedded in importer.

## `sources/perfetto/src/trace_processor/importers/proto/android_cpu_per_uid_module.h`
- Purpose: declares module API and internal accumulation maps for Android CPU-per-UID import.
- Key state: global `last_value_`, `cumulative_`, and per-cluster app/system totals.
- Integration role: module-level state complements per-sequence state stored in `AndroidCpuPerUidState`.
- Study notes: split between sequence-local and global state is important for understanding incremental packet semantics.

## `sources/perfetto/src/trace_processor/importers/proto/android_cpu_per_uid_state.cc`
- Purpose: trivial constructor/destructor definition for sequence-local CPU-per-UID state.
- Integration role: concrete `CustomState` type attached to packet sequence state generation.
- Study notes: behavior lives entirely in consuming module; this file mainly satisfies vtable/translation-unit needs.

## `sources/perfetto/src/trace_processor/importers/proto/android_cpu_per_uid_state.h`
- Purpose: declares sequence-local state for Android CPU-per-UID incremental decoding.
- Key fields: `cluster_count` and `last_values` keyed by `(uid, cluster)`.
- Integration role: lets each intern sequence accumulate partial counter deltas independently before module-global totals are computed.
- Risks/study notes: `cluster_count` is not default-initialized in visible code, so correctness depends on packets providing it before use.

## `sources/perfetto/src/trace_processor/importers/proto/android_kernel_wakelocks_module.cc`
- Purpose: imports kernel wakelock cumulative counters, tracks wakelock metadata by ID, and emits per-name/type counters.
- Key logic: learns ID→metadata mappings from `wakelock()` descriptors, accumulates delta values into `wakelock_last_values`, updates counters in ms-scaled tracks, and increments stats for traced error flags and malformed IDs.
- Dependencies/integration: uses sequence-local `AndroidKernelWakelockState`, `EventTracker`, `TrackTracker`, `StatsTracker`, and kernel wakelock error constants.
- Risks/study notes: reused wakelock IDs are treated as stats-worthy anomalies and skipped; missing names in a packet are held constant; counter pushes multiply by `1e6`, converting ms to ns-like units while blueprint unit remains `"ms"`.

## `sources/perfetto/src/trace_processor/importers/proto/android_kernel_wakelocks_module.h`
- Purpose: declares Android kernel wakelock proto module.
- Key API: `ParseTracePacketData` and private `UpdateCounter`.
- State: interned string IDs for wakelock type labels.
- Study notes: header shows parsing is one-stage here; no custom tokenization path is needed.

## `sources/perfetto/src/trace_processor/importers/proto/android_kernel_wakelocks_state.cc`
- Purpose: trivial implementation file for wakelock custom sequence state.
- Integration role: owns no behavior beyond construction lifetime.
- Study notes: substantive semantics are encoded in the header/member layout plus consuming module logic.

## `sources/perfetto/src/trace_processor/importers/proto/android_kernel_wakelocks_state.h`
- Purpose: declares per-sequence state for kernel wakelock import.
- Key structures: `Metadata` (`name`, `type`) keyed by wakelock ID and `LastValue` keyed by wakelock name.
- Integration role: supports incremental decoding where IDs and delta values may arrive across packets.
- Risks/study notes: name-keyed `wakelock_last_values` means different IDs reusing the same name collapse onto one time series.

## `sources/perfetto/src/trace_processor/importers/proto/android_probes_module.cc`
- Purpose: high-level proto module for assorted Android probes, handling both normal packet parsing and special tokenization-time splitting/descriptor ingestion.
- Key symbols: field registration for battery, power rails, Android logs, packages/user lists, energy breakdowns, entity state, system properties, Bluetooth events, etc.; `TokenizePacket` special-cases untimestamped descriptors and multi-event packets; `ParseTracePacketData` dispatches to `AndroidProbesParser`.
- Dependencies/integration: coordinates `AndroidProbesTracker`, `AndroidProbesParser`, `BlobPacketWriter`, `ClockTracker`, import logs, and sorter stream.
- Risks/study notes: power rails and Android logs are rewritten into synthetic trace packets for proper per-event sorting; several descriptor packets are consumed at tokenization and never reach parse stage; correctness depends on clock conversion success.

## `sources/perfetto/src/trace_processor/importers/proto/android_probes_module.h`
- Purpose: declares Android probes proto module and its helper entrypoints for descriptor/package/user parsing.
- Key API: `TokenizePacket`, `ParseTracePacketData`, `ParseTraceConfig`, and descriptor/package helper methods.
- State: owns `AndroidProbesTracker`, `AndroidProbesParser`, and context pointer.
- Study notes: this module is the orchestration layer; fine-grained semantics live mostly in `AndroidProbesParser` and `AndroidProbesTracker`.

## `sources/perfetto/src/trace_processor/importers/proto/android_probes_parser.cc`
- Purpose: implements detailed parsing for Android battery, power rails, energy breakdowns, Android logs, game interventions, system properties, Bluetooth trace events, and aflags.
- Key symbols: `MapToFriendlyPowerRailName`; many `Parse*` methods; `ArgsTracker` for rail packet metadata and Bluetooth slice args; track blueprints for counters/slices; enum-to-`StringId` mappers for aflags fields.
- Dependencies/integration: deeply tied to `TrackTracker`, `EventTracker`, `SliceTracker`, `MetadataTracker`, `ProcessTracker`, `ImportLogsTracker`, `StatsTracker`, and `AndroidProbesTracker`.
- Risks/study notes: combines raw field parsing with domain-specific normalization; some parsing paths silently skip bad clock conversions or unmapped values; Android log message reconstruction concatenates args into a fixed 4096-byte buffer and truncates via `SprintfTrunc`.

## `sources/perfetto/src/trace_processor/importers/proto/android_probes_parser.h`
- Purpose: declares the detailed Android probes parsing surface.
- Key API: per-domain `Parse*` methods for rails, logs, statsd metadata, game interventions, battery, energy, entity residency, display state, sysprops, aflags, and Bluetooth events.
- State: stores context/tracker plus a large set of pre-interned `StringId` constants used as arg keys and normalized enum strings.
- Study notes: header reveals parser is performance-oriented through cached IDs and single shared `ArgsTracker`.

## `sources/perfetto/src/trace_processor/importers/proto/android_probes_tracker.cc`
- Purpose: trivial constructor/destructor implementation for Android probes tracker.
- Integration role: storage-backed metadata holder for power rail and energy descriptors.
- Study notes: logic is concentrated in the header’s inline methods.

## `sources/perfetto/src/trace_processor/importers/proto/android_probes_tracker.h`
- Purpose: stores Android probes descriptor/state lookup tables for packages, power rails, energy consumers, and entity states.
- Key API: dedupe package insertion, session/index→`TrackId` power rail lookup, energy consumer descriptor lookup/set, entity state descriptor lookup/set.
- Dependencies/integration: uses `TraceStorage` for `StringId` interning when synthesizing combined entity-state names.
- Risks/study notes: most behavior is inline; repeated descriptors are ignored; power rail tracks are session-scoped and sparse-vector indexed.

## `sources/perfetto/src/trace_processor/importers/proto/app_wakelock_module.cc`
- Purpose: tokenizes and parses app wakelock bundles, de-interning bundled events so acquire/release edges can be globally time-sorted and turned into slices.
- Key symbols: `TokenizePacket` walks `intern_id` and `encoded_ts` arrays, reconstructs real timestamps and acquire bit, looks up interned `AppWakelockInfo`, rewrites synthetic packets, and sorts them; `ParseWakelockBundle` pairs begin/end via hash cookie over wakelock attributes.
- Dependencies/integration: uses interned-data lookup from `PacketSequenceStateGeneration`, `BlobPacketWriter`, `TrackCompressor`, `SliceTracker`, and stats.
- Risks/study notes: pairing uses a Murmur-hashed composite instead of explicit cookie, so theoretical collisions exist; missing interned IDs increment stats and skip event; slice matching relies on acquire/release symmetry in data source.

## `sources/perfetto/src/trace_processor/importers/proto/app_wakelock_module.h`
- Purpose: declares app wakelock proto module.
- Key API: `TokenizePacket`, `ParseTracePacketData`, private `ParseWakelockBundle`, and sorter push helper.
- State: context pointer plus interned arg-name IDs for wakelock metadata.
- Study notes: header emphasizes two-phase design: de-intern/tokenize first, then normal parse/slice creation.
