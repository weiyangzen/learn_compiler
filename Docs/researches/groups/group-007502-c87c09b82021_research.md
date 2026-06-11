## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_dumpstate_event_parser.cc`
- Purpose: parses `AndroidDumpstateEvent::kBatteryStatsHistoryEvent` payloads into Perfetto counters/slices for battery stats history, battery counters, and wakelocks. Entry flow is `Parse` -> `ProcessBatteryStatsHistoryItem` -> specialized sub-parsers.
- Important symbols/config: local translation tables map short checkin keys (`Enl`, `Pcn`, `Bs`, `Bp`, etc.) to stable event/state names and numeric enums; `StringToStatusOrInt64` centralizes integer parsing; track creation uses `track_tracker`, `slice_tracker`, `event_tracker`, and `track_compressor`.
- Dependencies/integration: depends on `AndroidBatteryStatsHistoryStringTracker` for history-string IDs -> `(uid,string)` lookup and version gating; emits into common track blueprints such as `kAndroidBatteryStatsBlueprint`, `kBatteryCounterBlueprint`, and `kAndroidScreenStateBlueprint`.
- Risks/study notes: parser is intentionally strict and returns `ErrStatus("Unhandled battery stats event")` for unknown records, so new Android keys can become hard failures; screen state remaps `0/1` to `1/2` to match another track convention; wakelock end events require battery stats version >= 36 because the HSP index is used as the overlap-disambiguating cookie.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_dumpstate_event_parser.h`
- Purpose: declares the sorter sink that consumes `AndroidDumpstateEvent` objects and exposes the battery-stats-history parsing helpers.
- Important symbols: constructor requires `TraceProcessorContext*` and `AndroidBatteryStatsHistoryStringTracker*`; `TokenizedBatteryStatsHistoryItem` is the core normalized representation of `prefix/key/value`.
- Integration role: this sits after tokenization/sorting and before storage emission, with all stateful output routed through `TraceProcessorContext`.
- Risks/study notes: helper methods return `StatusOr<bool>` to distinguish “not my format” from parse failure; callers need to preserve that contract when extending parsing.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_dumpstate_reader.cc`
- Purpose: line-oriented importer for Android dumpstate text files. It classifies lines into top-level dumpstate sections, forwards log/batterystats lines to specialized readers, and records every raw line into `android_dumpstate`.
- Important symbols/config: `Section` state machine recognizes `DUMPSYS`, log sections, `BLOCK STAT`, and `CHECKIN BATTERYSTATS`; special-case detection of standalone checkin batterystats begins on `9,0,i,vers,`.
- Dependencies/integration: owns an `AndroidBatteryStatsReader`, lazily creates a `BufferingAndroidLogReader`, updates `TraceStorage::android_dumpstate_table`, and opportunistically sets timezone offset from `alarm` dumpsys output via `clock_tracker`.
- Risks/study notes: section/service parsing is marker-driven and format-sensitive; timezone extraction only works for the exact `nowRTC=... nowELAPSED=...` line shape; raw-line insertion happens for all sections, so noisy dumpstates still expand storage even if higher-level parsing ignores content.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_dumpstate_reader.h`
- Purpose: declares the dumpstate `ChunkedLineReader` adapter and its section-tracking state.
- Important symbols: overloaded `ParseLine` supports injection of an external `BufferingAndroidLogReader`; `MaybeSetTzOffsetFromAlarmService` is `protected` to allow testing/subclass hooks.
- Integration role: bridges generic chunked text parsing with Android-specific dispatch to logs and battery stats.
- Risks/study notes: current state is stored as raw `StringView`/`StringId` pairs, so correctness depends on per-line control flow rather than explicit structured section objects.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_event.cc`
- Purpose: provides log-format detection utilities and a cheap file-level heuristic for “is this Android logcat text?”.
- Important symbols/config: `DetectFormat` distinguishes `kPersistentLog` vs `kBugreport` by token layout and priority-column position; `IsAndroidLogcat` scans only the first 4 KiB and skips `--------` marker lines.
- Dependencies/integration: uses `base::SplitString` and `StringView`; called before full parsing to select/import the right reader path.
- Risks/study notes: detection is heuristic, not grammar-complete; converting the line to `std::string` for tokenization is simple but allocates; files with long marker prefixes or malformed first lines may evade detection.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_event.h`
- Purpose: defines the normalized `AndroidLogEvent` payload sent through `TraceSorter`.
- Important symbols: `Format` enum, `DetectFormat`, `IsAndroidLogcat`, and equality operator used by deduplication; payload stores `pid`, `tid`, priority enum value, and interned `tag`/`msg`.
- Integration role: this is the ABI-like event object shared between tokenizer/reader, sorter, deduper, and parser.
- Risks/study notes: equality deliberately ignores timestamp, which is required for same-ms dedupe logic elsewhere.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_event_parser.cc`
- Purpose: terminal parser stage for `AndroidLogEvent`; inserts parsed events into `android_log` storage.
- Important symbols: `Parse` fills `tables::AndroidLogTable::Row`, resolves `utid` through `process_tracker`, and copies priority/tag/message.
- Dependencies/integration: depends on `TraceProcessorContext::process_tracker` and `storage`; meant to run under `TraceSorter`.
- Risks/study notes: thread/process identity is inferred only from `(tid,pid)` at parse time, so upstream parsing errors directly affect log table linkage.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_event_parser.h`
- Purpose: declares the sorter sink for `AndroidLogEvent`.
- Important symbols: minimal API, just constructor, destructor, and `Parse`.
- Integration role: clean separation between text parsing and table insertion keeps tests able to mock sorter sinks.
- Risks/study notes: no internal state beyond `context_`, so behavioral complexity lives upstream in readers/tokenizers.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_reader.cc`
- Purpose: parses logcat text lines into `AndroidLogEvent`s, handles year inference, optional timezone deferral, buffering, and duplicate suppression variants.
- Important symbols/config: `ReadNumAndAdvance` is the token parser for both integer and scaled-decimal fields; `GuessYear` uses sorter max timestamp + clock conversion; `ProcessEvent` optionally buffers until `clock_tracker->timezone_offset()` is known.
- Dependencies/integration: emits via `TraceSorter::Stream<AndroidLogEvent>` to `AndroidLogEventParser`; uses `clock_tracker`, `clock_converter`, `stats_tracker`, and proto Android log priority enums.
- Risks/study notes: format detection is locked on the first valid line and mixed-format streams still reuse that decision; MM-DD lines rely on guessed/default year, so cross-year logs can skew; buffered pre-TZ events are stored at millisecond resolution, matching dumpstate but losing sub-ms distinctions for that deferred path.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_reader.h`
- Purpose: declares the core reader plus `BufferingAndroidLogReader` and `DedupingAndroidLogReader`.
- Important symbols: `TimestampedAndroidLogEvent` is the dedupe key `(ms timestamp, event, matched)`; base class exposes overridable `ProcessEvent`, `SendToSorter`, and `FlushNonTzAdjustedEvents`.
- Integration role: supports a two-phase import pattern where persistent logcat is buffered first and dumpstate log sections are filtered against it later.
- Risks/study notes: dedupe is intentionally one-shot via `matched`; repeated duplicate events at the same timestamp are not all suppressed unless buffered input contained corresponding multiplicity.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_log_unittest.cc`
- Purpose: exercises parsing for persistent logs, full-date logs, mixed date formats, bugreport layout, and dedupe behavior.
- Important symbols/config: builds a near-real `TraceProcessorContext`, uses `EventParserMock` as a sorter sink, and checks exact timestamps with `base::MkTime`.
- Dependencies/integration: validates `AndroidLogReader`, `BufferingAndroidLogReader`, and `DedupingAndroidLogReader` against `stats::android_log_num_failed`.
- Risks/study notes: tests confirm parser support for variable fractional precision and for tags containing colons; they do not cover timezone deferral or malformed input recovery in depth.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/chunked_line_reader.cc`
- Purpose: generic adapter from chunked byte streams to newline-delimited `ParseLine` callbacks.
- Important symbols/config: `Append` stitches leftover fragments; `SpliceAtNewLine` splits at `\n`; `Parse` fast-paths the no-buffer case and preserves unterminated tail data in `buffer_`.
- Dependencies/integration: built on `ChunkedTraceReader`, `TraceBlob`, and `TraceBlobView`; reused by dumpstate/log-style text readers.
- Risks/study notes: returned `line` excludes the newline despite the comment in the header claiming inclusion; EOF leftovers are only surfaced through `EndOfStream`, not `ParseLine`.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/chunked_line_reader.h`
- Purpose: declares the line-based adapter API over chunked trace reading.
- Important symbols: subclasses implement `ParseLine` and `EndOfStream`; `OnPushDataToSorter` flushes buffered leftovers.
- Integration role: standardizes incremental text parsing across importers that consume arbitrarily chunked blobs.
- Risks/study notes: header comment says newline is included in `line`, but implementation passes slices without `\n`; callers should trust observed behavior, not the comment.

## `sources/perfetto/src/trace_processor/importers/archive/BUILD.gn`
- Purpose: GN target definition for the archive importer module.
- Important symbols/config: source set `archive` includes gzip/tar/zip readers plus `archive_entry`; depends on `util:gzip`, `util:zip_reader`, `util:trace_type`, `android_bugreport`, and common forwarding/storage pieces.
- Integration role: archive readers are linked into trace-processor import flow so container formats can fan out to underlying parsers.
- Risks/study notes: dependency on `../android_bugreport` is important because ZIP import can special-case bugreports instead of treating members as independent traces.

## `sources/perfetto/src/trace_processor/importers/archive/archive_entry.cc`
- Purpose: defines ordering for archive members before tokenization.
- Important symbols/config: `trace_priority` ranks proto traces first, container traces next, generic traces after that, and symbol traces last; ordering falls back to file `name` then archive `index`.
- Dependencies/integration: depends on `TraceType` and `IsContainerTraceType`; used as the `std::map` key in tar/zip readers.
- Risks/study notes: ordering policy is semantically important because proto traces may establish clock sync needed by later imports; symbol traces are deliberately postponed.

## `sources/perfetto/src/trace_processor/importers/archive/archive_entry.h`
- Purpose: declares the sortable archive-member descriptor.
- Important symbols: `name`, `index`, `trace_type`, and `operator<`.
- Integration role: compact cross-reader utility for deterministic archive member scheduling.
- Risks/study notes: `name` participates in ordering, so archive member names can affect parse order among same-priority types.

## `sources/perfetto/src/trace_processor/importers/archive/gzip_trace_parser.cc`
- Purpose: streaming gzip decompressor that forwards decompressed chunks to an inner `ChunkedTraceReader`.
- Important symbols/config: strips optional systrace headers (`TRACE:\n` / `done. TRACE:\n`) on first chunk; uses a 32 MiB output buffer; supports concatenated gzip streams by resetting the decompressor at EOF.
- Dependencies/integration: either wraps an explicit inner reader or lazily creates a `ForwardingTraceParser` via `TraceProcessorContext` and `trace_file_tracker`.
- Risks/study notes: `OnPushDataToSorter` hard-fails on incomplete gzip state; decompressed output is only forwarded when the buffer fills or a gzip stream ends, so latency can be chunk-size dependent.

## `sources/perfetto/src/trace_processor/importers/archive/gzip_trace_parser.h`
- Purpose: declares the gzip wrapper reader.
- Important symbols: constructors for context-owned forwarding mode vs explicit inner-reader mode; `ParseUnowned` allows decompression from raw pointers.
- Integration role: reusable decompression layer ahead of any chunked trace parser.
- Risks/study notes: internal state tracks both decompressor input and output stream boundaries, so callers must eventually call `OnPushDataToSorter` for corruption/incompleteness checks.

## `sources/perfetto/src/trace_processor/importers/archive/tar_trace_reader.cc`
- Purpose: parses TAR archives incrementally, buffers member payloads, orders contained traces, and forwards each file to a `ForwardingTraceParser`.
- Important symbols/config: robust size parsing handles octal and base-256 TAR encodings; `Header::GetTarFileType`, `ParseMetadata`, and `ParseContent` drive the state machine; GNU long names (`typeflag 'L'`) are supported.
- Dependencies/integration: relies on `TraceBlobViewReader`, `ArchiveEntry`, `GuessTraceType`, `trace_file_tracker`, and deferred parser creation in `OnPushDataToSorter`.
- Risks/study notes: full member contents are accumulated before forwarding, so large archives can be memory-heavy; parser tolerates heap-dump-like segmentation issues analogously by buffering whole files, but non-regular tar types with nonzero size are rejected.

## `sources/perfetto/src/trace_processor/importers/archive/tar_trace_reader.h`
- Purpose: declares the TAR importer state machine and deferred file list.
- Important symbols: `Metadata`, `File`, `State`, and `ordered_files_`; parsing helpers return `StatusOr<ParseResult>`.
- Integration role: container reader implementation under the generic `ChunkedTraceReader` interface.
- Risks/study notes: declarations for `ParseLongName`/`ParsePadding` exist but are unused in the visible implementation, suggesting either planned refactoring or stale API surface.

## `sources/perfetto/src/trace_processor/importers/archive/zip_trace_reader.cc`
- Purpose: parses ZIP archives and either treats them as Android bugreports or decompresses each member and forwards it as an ordered inner trace.
- Important symbols/config: `zip_reader_.TakeFiles()`, `AndroidBugreportReader::IsAndroidBugReport`, per-member `GuessTraceType`, and deterministic ordering via `ArchiveEntry`.
- Dependencies/integration: uses `util::ZipReader`, `ForwardingTraceParser`, `trace_file_tracker`, and optional `AndroidBugreportReader`.
- Risks/study notes: current implementation decompresses members into an intermediate `std::vector<uint8_t>` then copies again into `TraceBlob`, explicitly noted as inefficient; compressed size, not uncompressed size, is stored in `trace_file_tracker`.

## `sources/perfetto/src/trace_processor/importers/archive/zip_trace_reader.h`
- Purpose: declares the ZIP container reader.
- Important symbols: `File` pairs `TraceFileTable::Id` with decompressed `TraceBlobView`; keeps `android_bugreport_reader_` and a parser list for post-extraction callbacks.
- Integration role: top-level archive importer for ZIP-based traces and bugreports.
- Risks/study notes: behavior splits sharply between “bugreport zip” and “generic zip”; downstream code must account for those different lifecycles.

## `sources/perfetto/src/trace_processor/importers/art_hprof/BUILD.gn`
- Purpose: GN target for ART HPROF heap-dump importing.
- Important symbols/config: `art_hprof` source set includes graph model/builder/resolver/parser/types; depends on common importer infra, storage, tables, and `trace_blob_view_reader`.
- Integration role: packages the full heap-graph import pipeline into one linkable module.
- Risks/study notes: no dedicated tests are visible in this subset, so correctness assurance here depends on in-code stats/error counters and external integration tests.

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_heap_graph.h`
- Purpose: lightweight owning container for parsed HPROF heap graph data before storage population.
- Important symbols: maps of `objects_`, `classes_`, `strings_`, timestamp, and `GetRootTypeName`; move-only semantics avoid accidental graph copies.
- Dependencies/integration: stores `Object`, `ClassDefinition`, and `StringId` values produced by the builder/resolver and consumed by `ArtHprofParser`.
- Risks/study notes: `heap_id_to_name_` exists but is unused in visible code; `GetRootTypeName` covers known enum values and falls back to `"UNKNOWN"`.

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_heap_graph_builder.cc`
- Purpose: parses raw HPROF records into intermediate classes/objects/roots/strings, then invokes `HeapGraphResolver` to finalize the graph.
- Important symbols/config: `RankRootType` implements proto-compatible root precedence; `kPrimitiveArrayTypes` maps normalized class names to `FieldType`; parsing covers UTF8 strings, class defs, heap-dump segments, root records, class dumps, instance dumps, object arrays, primitive arrays, and heap names.
- Dependencies/integration: driven by abstract `ByteIterator`; writes stats via `stats_tracker`; later hands ownership to `HeapGraphResolver`.
- Risks/study notes: heap-dump segment parsing is intentionally lenient and allows sub-records to overshoot segment boundaries, incrementing `hprof_segment_overshoot_counter`; primitive arrays require prior discovery of synthetic primitive-array class IDs, so ordering/content issues can surface as parsing errors.

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_heap_graph_builder.h`
- Purpose: declares the HPROF byte-reading abstraction, debug stats, graph resolver interface, and graph builder.
- Important symbols: `ByteIterator` is the parser’s data-source contract; `DebugStats::Write` maps counters into `stats::...`; builder methods are explicitly organized by phase.
- Dependencies/integration: central header tying together model/types/storage/context; `GetFieldTypeSize` is a shared utility for both parsing and resolving.
- Risks/study notes: `ByteIterator::ReadId` only makes sense for 4- or 8-byte IDs in the visible implementation, so odd HPROF ID widths would be unsupported unless another iterator handles them.

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_heap_graph_resolver.cc`
- Purpose: post-processing pass that resolves references, decodes field values and arrays, marks reachability, decodes Java strings, computes self sizes, and attributes native sizes.
- Important symbols/config: `ReadBigEndian` helpers interpret HPROF payloads; `MarkReachableObjects` skips `java.lang.ref.Reference.referent` for weak/phantom/finalizer classes; `DecodeJavaString` supports byte- and char-backed string arrays; `CalculateNativeSizes` follows Cleaner -> CleanerThunk -> NativeAllocationRegistry chains.
- Dependencies/integration: mutates `objects_`, `classes_`, and `roots_` in place and updates `stats_tracker` on malformed data.
- Risks/study notes: class-hierarchy walking is depth-capped at 100; string decoding assumes classic `value`/`offset`/`count` layouts and may miss newer compact-string variants beyond byte/char arrays; object-array reference names are synthetic `"[i]"`.

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_hprof_model.h`
- Purpose: core in-memory model for HPROF entities: `Field`, `Reference`, `ClassDefinition`, and `Object`.
- Important symbols/config: field values and array payloads are `std::variant`-based; `Object` carries raw bytes, parsed fields, pending/static references, root/reachability metadata, decoded string, native size, and optional self-size override.
- Dependencies/integration: shared between builder, resolver, and parser-to-storage population.
- Risks/study notes: `GetArrayData<T>` returns a copy rather than a view; `GetArrayElementCount()` depends on parsed `array_data_`, so raw primitive arrays report zero until resolver processing.

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_hprof_parser.cc`
- Purpose: top-level `ChunkedTraceReader` for ART HPROF files. It initializes the byte iterator/builder, parses incrementally, builds the heap graph at end-of-stream, and populates heap-graph tables.
- Important symbols/config: nested `TraceBlobViewIterator` implements `ByteIterator` over `TraceBlobViewReader`; `PopulateClasses`, `PopulateObjects`, `PopulateReferences`, and `PopulateFieldValues` map graph entities into profiler tables; array blobs are hashed with Murmur and copied into `storage->mutable_hprof_array_blobs()`.
- Dependencies/integration: uses `process_tracker`, `stats_tracker`, heap graph tables, and `TraceStorage`; root graph sample is attached to `upid` for process 0.
- Risks/study notes: `Parse` increments `hprof_header_errors` if header parsing initially fails but still keeps going; `unknown_class_id` in `PopulateObjects` is default-constructed and only used for primitive arrays without a resolved class, which is worth checking against table semantics; parser clears internal maps after each completed graph, so one reader instance is effectively single-graph-at-a-time.

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_hprof_parser.h`
- Purpose: declares the top-level parser and its internal iterator plus HPROF-to-table ID maps.
- Important symbols: constants for record header layout, class-kind defaults, and iterator methods like `CanReadRecord`/`Shrink`.
- Integration role: unifies chunked input parsing with later storage population and row-ID backreferences.
- Risks/study notes: `TraceBlobViewIterator` comment says “Pushes more HPROF chunks in for parsin.” and its `ReadId` interface is narrow; extending to alternate ID widths would require coordinated changes.

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_hprof_types.h`
- Purpose: type/enum definitions for HPROF tags, heap sub-tags, field types, object types, and the file header.
- Important symbols: `HprofTag`, `HprofHeapRootTag`, `HprofHeapTag`, `FieldType`, `ObjectType`, and mutable `HprofHeader`.
- Integration role: shared low-level schema between the builder, resolver, model, and parser.
- Risks/study notes: root-tag coverage includes Android-specific values; default `HprofHeader::id_size_` is 4, so forgetting to parse a real header can silently bias subsequent reads.

## `sources/perfetto/src/trace_processor/importers/art_method/BUILD.gn`
- Purpose: GN targets for ART method tracing import.
- Important symbols/config: splits a tiny `art_method_event` source set from the main `art_method` source set; main target includes parser plus both legacy and v2 tokenizers.
- Dependencies/integration: links against sorter, common importer infra, storage/types, and `trace_blob_view_reader`; pulls protobuf zero enums for clock IDs.
- Risks/study notes: presence of both `art_method_tokenizer` and `art_method_v2_tokenizer` indicates two wire formats must coexist.

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_event.h`
- Purpose: normalized event struct for ART method trace entries.
- Important symbols: `tid`, optional `comm`, interned `method`, action enum `{kEnter,kExit}`, and optional source metadata (`pathname`, `line_number`).
- Integration role: sorter payload shared between tokenizers and `ArtMethodParser`.
- Risks/study notes: no explicit timestamp field because time is assigned by the tokenizer at stream-push time.

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_parser.cc`
- Purpose: converts `ArtMethodEvent`s into thread-scoped slices representing Java/Kotlin method execution.
- Important symbols/config: `kArtMethodTracingBlueprint` defines the track family; `Parse` interns/updates thread names, begins slices on enter, ends on exit, and attaches optional `pathname`/`line_number` args.
- Dependencies/integration: relies on `process_tracker`, `track_tracker`, `slice_tracker`, and `ArgsTracker`.
- Risks/study notes: exit events blindly call `slice_tracker->End` on the thread track, so stack correctness depends on tokenizer preserving per-thread nesting/order.

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_parser.h`
- Purpose: declares the sorter sink for ART method events.
- Important symbols: stores interned arg keys for `"pathname"` and `"line_number"`.
- Integration role: thin endpoint layer after tokenizer/sorter.
- Risks/study notes: parser-side state is minimal; most correctness issues will originate in tokenizer format handling.

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_tokenizer.cc`
- Purpose: tokenizer for legacy ART method trace formats, supporting both non-streaming text-header traces and streaming opcode-based traces.
- Important symbols/config: detects mode from initial magic; parses `*version`, `*threads`, `*methods`, `*end` sections for non-streaming traces; streaming mode handles inline thread/method records plus a summary block; `kMinV3RecordSize` guards fixed-offset reads.
- Dependencies/integration: emits `ArtMethodEvent`s through a sorter stream backed by `ArtMethodParser`; uses `clock_tracker` to convert MONOTONIC timestamps.
- Risks/study notes: method metadata parsing mirrors Android Studio/perflib’s tolerant but idiosyncratic rules; record parsing assumes action bits in low two bits of `methodid_action`; incomplete traces hard-fail in `OnPushDataToSorter`.

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_tokenizer.h`
- Purpose: declares the legacy tokenizer, its two sub-parsers, and the thread/method lookup tables.
- Important symbols: `SubParser = variant<Detect, NonStreaming, Streaming>`, `Method`, `Thread`, and parser-state enums; `clock_` distinguishes wall vs dual clock handling.
- Integration role: single entry point that hides format divergence while presenting standard `ChunkedTraceReader` behavior.
- Risks/study notes: state is spread across parser variant plus shared maps/clock/version fields, so debugging requires tracking both global and mode-specific state machines.

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_v2_tokenizer.cc`
- Purpose: tokenizer for a newer ART method trace v2 format using compact binary opcodes and signed LEB128 deltas.
- Important symbols/config: parses a fixed 32-byte header with TSC timing data; opcodes cover thread info, method info, trace entries, and summary; `DecodeSignedLeb128` is the core variable-length delta decoder; method exits infer the method ID from a per-thread stack.
- Dependencies/integration: emits `ArtMethodEvent`s through `ArtMethodParser`, converts timestamps with `clock_tracker`, and writes parsed summary key/value pairs into `metadata_tracker`.
- Risks/study notes: dual-clock mode currently ignores the second timestamp except for skipping it; method-stack underflow falls back to `prev_method_value`, which is a recovery heuristic rather than guaranteed-correct reconstruction; summary completeness is detected by finding `*end` in a buffered string, so malformed summaries can keep the trace “incomplete.”
