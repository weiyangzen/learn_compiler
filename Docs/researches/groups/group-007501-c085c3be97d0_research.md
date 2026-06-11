## `sources/perfetto/src/trace_processor/core/util/sort.h`
- Purpose: header-only sorting utilities for trace-processor internals, with two distinct algorithms: stable LSD radix sort for fixed-width unsigned/big-endian keys and non-stable MSD radix sort for variable-length string keys.
- Important symbols: `internal::GetRadix`, `internal::CountingSortPass`, `RadixSort`, and `MsdRadixSort`. `RadixSort` requires `T` to be trivially copyable, external scratch storage, and a reusable `counts` buffer sized for `1 << 16`.
- Dependencies/config: relies on `perfetto/ext/base/endian.h`; 16-bit radix extraction explicitly converts from big-endian to host order, so callers must supply keys in big-endian byte order for multi-byte numeric correctness.
- Integration role: low-level performance primitive intended to avoid generic comparator costs in hot paths; MSD variant is iterative via `WorkItem` stack to avoid recursive depth issues.
- Risks: `RadixSort` contract is easy to misuse because tests show native-endian 32-bit smoke coverage but comments state big-endian input is required; wrong key byte order silently mis-sorts. `MsdRadixSort` copies subranges into scratch on each partition and falls back to `std::sort` at size `<= 24`, so small-bucket behavior is comparator-based and explicitly unstable.
- Study notes: LSD path does “ping-pong” between `begin` and `scratch_begin`; caller must use returned pointer. MSD bucket `0` is “string ended before current depth”, which preserves prefix ordering like `"ban" < "banana"`.

## `sources/perfetto/src/trace_processor/core/util/sort_benchmark.cc`
- Purpose: microbenchmarks comparing custom radix sorts against standard library sorts for fixed-width numeric keys and string keys.
- Important symbols: `PodObject`, `StringPtr`, tag-dispatched `LsdSorter<>`/`MsdSorter<>`, `BM_DataframeSortLsd`, `BM_DataframeSortMsd`, and `IsBenchmarkFunctionalOnly()` gated by `BENCHMARK_FUNCTIONAL_TEST_ONLY`.
- Dependencies: Google Benchmark, `<random>`, and `sort.h`. `StringPtr` is deliberately trivially copyable so it can be fed to `MsdRadixSort`.
- Integration role: provides perf evidence for adopting/custom-tuning `sort.h`; benchmark sizes scale from tiny functional runs to multi-million-element runs.
- Risks: `LsdSorter<RadixSortTag>` passes `reinterpret_cast` of native `uint64_t` keys without endian conversion, while `sort.h` documents big-endian expectations for multi-byte keys; benchmark results may reflect host-endian behavior rather than the documented contract. The MSD baseline uses `std::sort`, not `std::stable_sort`, so stability tradeoffs are not compared there.
- Study notes: benchmarks rebuild a working copy each iteration, so they mostly measure sort cost rather than input generation cost.

## `sources/perfetto/src/trace_processor/core/util/sort_unittest.cc`
- Purpose: correctness tests for radix sorting utilities across numeric, struct, odd-width-key, stability, and string cases.
- Important symbols/tests: `RadixSort.SmokeTest`, `LargeRandomTest`, `StructSort`, `OddKeyWidth`, `Stability`; `MsdRadixSort.SmokeTest`, `LargeRandomStringTest`, `SingleElementBuckets`.
- Dependencies: `perfetto/ext/base/endian.h`, `perfetto/ext/base/string_utils.h`, and GTest/GMock matchers.
- Integration role: codifies the intended API contract around scratch/counts buffers, stable behavior for LSD sort, and lexicographic ordering for MSD string sort.
- Risks: numeric tests are mixed about endianness: `LargeRandomTest` converts to big-endian before sort, but `SmokeTest` and `StructSort` sort native-endian integers directly. That leaves the externally visible contract somewhat ambiguous and may mask portability issues on different host endianness.
- Study notes: `OddKeyWidth` confirms the 16-bit-pass loop plus final 8-bit pass design; `Stability` explicitly validates preservation of equal-key order via the `value` field.

## `sources/perfetto/src/trace_processor/core/util/span.h`
- Purpose: minimal C++17 backport of a mutable contiguous-range view similar to `std::span`.
- Important symbols: template `Span<T>` with public members `b`, `e`, plus `begin()`, `end()`, `size()`, `empty()`.
- Dependencies/config: only `<cstddef>`; intentionally tiny and POD-like.
- Integration role: lightweight range carrier where introducing full `std::span` is unavailable or undesirable.
- Risks: no bounds checking, no `const T` convenience aliases beyond `const_iterator = T*`, and public raw pointers make misuse easy. It represents only `[b,e)` and does not encode ownership or lifetime.
- Study notes: this is a deliberately bare abstraction, useful mainly for generic iteration and size calculation.

## `sources/perfetto/src/trace_processor/core/util/type_set.h`
- Purpose: compact type-tag set/hierarchy utility that stores one active tag from a compile-time list and supports checked upcasts/downcasts between related `TypeSet`s.
- Important symbols: `TypeSet<Ts...>`, `Contains`, `Is`, `IsAnyOf`, `Upcast`, `TryDowncast`, `GetTypeIndex`, `VariantTypeAtIndex`, and private compile-time mapping helpers.
- Dependencies: standard type-traits/variant/optional utilities plus `perfetto/base/logging.h` for `PERFETTO_CHECK`/`PERFETTO_DCHECK`.
- Integration role: a 4-byte runtime discriminator for schema/type-tag systems where `std::variant` storage would be wasteful and only the active type identity matters.
- Risks: comments say all types must be unique, but no explicit static assertion enforces uniqueness in visible code; duplicate tags would break index semantics. `TypeSet()` is deleted, so every instance must be explicitly initialized with a valid tag.
- Study notes: `Upcast` is compile-time validated by checking all source tags exist in target; `TryDowncast` is runtime-checked via a precomputed mapping array. `VariantTypeAtIndex` is a useful bridge when variant ordering mirrors `TypeSet` ordering.

## `sources/perfetto/src/trace_processor/core/util/type_set_unittest.cc`
- Purpose: exercises `TypeSet` construction, indexing, membership checks, hierarchy conversion, and variant mapping.
- Important symbols/tests: `Construction`, `Index`, `IsMethod`, `IsAnyOf`, `ImplicitUpcast`, `ExplicitUpcast`, `TryDowncast`, `GetTypeIndex`, `VariantTypeAtIndex`, `ContainsMethod`, `ComplexHierarchy`.
- Dependencies: GTest/GMock and standard type utilities.
- Integration role: documents expected semantics of both compile-time and runtime aspects of `TypeSet`.
- Risks: most “should not compile” guarantees are only comments, not negative compile tests, so regressions in SFINAE/static-assert behavior would not be caught here.
- Study notes: namespace is `perfetto::trace_processor::core::dataframe`, while the implementation type lives in `core`; tests emphasize logical usage rather than storage-size guarantees.

## `sources/perfetto/src/trace_processor/demangle.cc`
- Purpose: platform/build-config-dependent symbol demangling wrapper for trace processor consumers.
- Important symbols: `demangle::Demangle(const char*) -> std::unique_ptr<char, base::FreeDeleter>`.
- Dependencies/config: `PERFETTO_LLVM_DEMANGLE` prefers LLVM demangler; otherwise non-Windows uses `abi::__cxa_demangle`; Windows returns `nullptr`. Depends on `perfetto/base/build_config.h`.
- Integration role: centralizes demangling policy behind one API and hides portability differences from callers.
- Risks: failure is signaled by `nullptr`, including “already demangled or unchanged” in the LLVM path, so callers cannot distinguish unsupported input from a no-op result. LLVM path copies through `std::string` and then allocates `malloc` output, adding overhead.
- Study notes: comments note LLVM handles more schemes than Itanium, including Rust `_R` names.

## `sources/perfetto/src/trace_processor/export_json.cc`
- Purpose: main JSON trace exporter from `TraceStorage`/`TraceProcessorStorage` into Catapult-compatible trace-event JSON plus metadata, stats, flows, and memory dumps.
- Important symbols: `JsonExporter`, nested `TraceFormatWriter`, nested `ArgsBuilder`, `ExportJson` overloads, helper `LowerBoundIndex`, and numerous legacy event key constants. Export phases are sequenced in `JsonExporter::Export()`.
- Dependencies: heavy integration with storage tables, metadata/stats enums, args utilities, DOM/JSON parser/serializer, track blueprints, and process/thread/trace-file state. `FileWriter` adapts raw `FILE*` to `OutputWriter`.
- Integration role: this is the compatibility boundary from trace-processor internal tables to external Chrome/legacy JSON format. It handles pid/tid deduplication, legacy raw-event translation, async event ordering, label/metadata/argument filtering, and both OS/chrome memory dump shapes.
- Risks: very stateful and format-specific. Async event ordering is manually merged across three vectors and depends on subtle timestamp tie-breaking; regressions here would be hard to spot. PID/TID deduplication substitutes descending `uint32_t`-range values, which preserves uniqueness but may surprise downstream tools. Stats export now explicitly rejects multi-machine/multi-non-container-trace sessions. `DoWriteEvent` only copies simple JSON scalar types when filtering args, so richer unexpected event members would be skipped in the filtered path.
- Study notes: `ArgsBuilder` performs significant schema rewriting: flattens `debug`, extracts `legacy_trace_source_id`, rewrites `task.posted_from` to `src_*`, and normalizes `source` fields. `ExportSlices` is the densest logic: thread sync slices, async slices, global/process instant slices, legacy Chrome async IDs, virtual-track thread timing, and unsupported cases all branch there. `GetCounterValue` assumes `counter_table` is globally timestamp-sorted and avoids dataframe APIs for binary-size reasons.

## `sources/perfetto/src/trace_processor/export_json.h`
- Purpose: internal header declaring JSON export entry points from `TraceStorage`.
- Important symbols: `ExportJson(const TraceStorage*, FILE*)` and test-focused overload taking `OutputWriter*` plus optional argument/metadata/label filters.
- Dependencies: internal storage header plus public export API types from `perfetto/ext/trace_processor/export_json.h`.
- Integration role: thin internal bridge between trace-processor internals and externally declared `OutputWriter`/predicate interfaces.
- Risks: minimal; behavior is entirely in `export_json.cc`.
- Study notes: comment explicitly marks the `OutputWriter*` overload as “For testing”, but production code in the `.cc` also uses it as the core implementation.

## `sources/perfetto/src/trace_processor/export_json_unittest.cc`
- Purpose: broad end-to-end coverage for JSON export behavior from constructed in-memory storage state.
- Important symbols/tests: fixture `ExportJsonTest`, helper `StringOutputWriter`, `ToJson`, `ToJsonValue`, and many scenario tests covering slices, metadata, stats, arg shaping, flows, legacy raw events, async events, filtering, and memory snapshots.
- Dependencies: extensive tracker setup (`ProcessTracker`, `TrackTracker`, `StatsTracker`, `MetadataTracker`, etc.), temp files, JSON DOM parsing, and many importer/common helpers.
- Integration role: serves as executable spec for exporter output shape and legacy compatibility expectations.
- Risks: tests are long and mostly snapshot-by-field; they verify many branches but can still miss ordering/format interactions outside enumerated scenarios. They also hardcode specific legacy phase/id behavior, making refactors risky.
- Study notes: especially valuable tests are `StorageWithStatsFromGzipWrappedProto`, `StorageWithStatsFromMultipleNonContainerTracesFails`, `DuplicatePidAndTid`, `AsyncEvents`, `LegacyAsyncEvents`, and the memory snapshot cases; these reveal non-obvious exporter policies.

## `sources/perfetto/src/trace_processor/forwarding_trace_parser.cc`
- Purpose: front-door parser multiplexer that detects trace type, configures sorting/clock context, instantiates the right `ChunkedTraceReader`, and forwards streamed blobs to it.
- Important symbols: `ConvertSortingMode`, `GetMinimumSortingMode`, `ForwardingTraceParser::Init`, `Parse`, `OnPushDataToSorter`, `OnEventsFullyExtracted`.
- Dependencies: trace-type guessing, reader registry, trace sorter, clock tracker, process tracker, trace-file tracker, and context forking. Uses builtin clock IDs from `builtin_clock.pbzero.h`.
- Integration role: central orchestration layer between raw input blobs and per-format readers. It enforces high-level policy such as full-sort requirements for many text/container formats and per-format global clock selection.
- Risks: parsing semantics depend heavily on `GetMinimumSortingMode`; adding a new trace type requires updating this switch and the clock-selection switch or behavior will be wrong. File-id special-case for nested ninja logs rejects containment. Context forking versus reuse for containers is subtle and correctness-critical.
- Study notes: proto traces add a deferred BOOTTIME identity sync rather than setting the global clock immediately; other formats set global clocks directly. Non-container traces get a forked per-trace context, while containers parse in the input context.

## `sources/perfetto/src/trace_processor/forwarding_trace_parser.h`
- Purpose: declaration of the forwarding parser implementing `ChunkedTraceReader`.
- Important symbols: constructor `(TraceProcessorContext*, tables::TraceFileTable::Id)`, overrides for `Parse`, `OnPushDataToSorter`, `OnEventsFullyExtracted`, and accessor `trace_type()`.
- Dependencies: `ChunkedTraceReader`, `TraceBlobView`, `TraceType`, trace-file table ID type, and status support.
- Integration role: public internal façade used by higher layers to consume arbitrary trace bytes without selecting a parser upfront.
- Risks: `trace_context_` is a raw pointer owned elsewhere; lifetime assumptions rely on context management outside this class.
- Study notes: state machine is simple: unknown type initially, initialize on first `Parse`, accumulate `trace_size_`, then finalize trace-file tracking in `OnEventsFullyExtracted`.

## `sources/perfetto/src/trace_processor/forwarding_trace_parser_unittest.cc`
- Purpose: unit tests for trace-type guessing heuristics rather than parser forwarding behavior proper.
- Important symbols/tests: `GuessTraceType_*` cases for empty input, JSON variants, ninja logs, HTML/systrace markers, proto, Fuchsia, and a BMP negative case.
- Dependencies: `GuessTraceType`/`TraceType` and GTest/GMock.
- Integration role: protects format-sniffing logic that gates reader selection in `ForwardingTraceParser::Init`.
- Risks: tests cover detection prefixes only; they do not exercise sorting-mode selection, context forking, clock setup, or error propagation.
- Study notes: HTML detection is intentionally case-insensitive and permissive; malformed/partial JSON arrays like `"[{\""` are treated as JSON traces.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/BUILD.gn`
- Purpose: GN build definition for Android bugreport importer components and their unit tests.
- Important configuration: source sets `android_log_event`, `android_dumpstate_event`, `android_bugreport`, and `perfetto_unittest_source_set("unittests")`.
- Dependencies: common Perfetto GN defaults plus trace processor storage/types/sorter/util modules, protobuf zero-copy targets, and GTest for unit tests.
- Integration role: packages bugreport parsing as composable source sets so other trace-processor targets can depend on specific event structs or the full importer stack.
- Risks: `android_dumpstate_event` is header-only here; dependency boundaries are narrow and intentional, so missing additions to `sources`/`deps` would break build integration when importer code expands.
- Study notes: the full `android_bugreport` target combines readers, parsers, and a `chunked_line_reader`, reflecting a line-oriented import pipeline distinct from binary trace readers.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_battery_stats_history_string_tracker.cc`
- Purpose: implementation of history string pool storage for battery-stats parsing.
- Important symbols: `SetStringPoolItem`.
- Dependencies: companion header and `base::ErrStatus`.
- Integration role: mutable backing store used while parsing battery stats before final post-sort processing/interning.
- Risks: accepts sparse indices by resizing with placeholder entries; large unexpected indices can grow memory abruptly. The returned status only rejects negative indices.
- Study notes: overwrite semantics are supported; exact-size append is optimized as `push_back`.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_battery_stats_history_string_tracker.h`
- Purpose: declares a simple vector-backed tracker for battery-stats “history string pool” items plus version state.
- Important symbols: `GetUid`, `GetString`, `SetStringPoolItem`, `battery_stats_version` getter/setter, internal `HistoryStringPoolItem`.
- Dependencies: `perfetto/base/logging.h`, `perfetto/public/compiler.h`, `base::StringView` include, and metadata table types, though several includes appear unused in visible code.
- Integration role: decouples raw battery-stats string-pool collection from later event parsing/interning; comments explain strings are intentionally not interned immediately.
- Risks: `GetUid`/`GetString` only guard against negative indices, not out-of-range positive indices, so callers must ensure the item exists. Header uses `std::vector` but does not include `<vector>` directly in the visible snippet.
- Study notes: `battery_stats_version_` is parser-side context shared through this tracker, not per-item metadata.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_battery_stats_reader.cc`
- Purpose: line-oriented parser for `dumpsys batterystats -c` checkin output, translating history lines into timestamped `AndroidDumpstateEvent`s for the sorter.
- Important symbols: `StringToStatusOrInt64`, `AndroidBatteryStatsReader::ParseLine`, `ProcessBatteryStatsHistoryEvent`, `SendToSorter`.
- Dependencies: string splitting/conversion utilities, clock tracker, sorter stream, dumpstate event/parser types, and clock snapshot proto enums.
- Integration role: bridges battery-stats textual records into the shared Android dumpstate event parsing path. It also owns `AndroidBatteryStatsHistoryStringTracker`, which the downstream parser uses.
- Risks: `current_timestamp_ms_` is incrementally updated and not visibly initialized in the constructor/header, so correctness depends on class default initialization elsewhere; in the visible header it is an uninitialized `int64_t`. `SetStringPoolItem` return value is ignored for `hsp` lines. Quoted-CSV handling is intentionally partial and assumes the quoted string is the last field.
- Study notes: `"9"` is treated as mandatory leading version token per line; `"hsp"` updates the string pool, `"h"` handles timestamp deltas and `:TIME:` adjustments, and `"0,i,vers,...` records battery-stats version. Events are converted from REALTIME clock to trace time before pushing to the sorter.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_battery_stats_reader.h`
- Purpose: declaration of the chunked line reader for battery-stats checkin streams.
- Important symbols: inheritance from `ChunkedLineReader`, methods `ParseLine`, `EndOfStream`, `ProcessBatteryStatsHistoryEvent`, `SendToSorter`, and unused declaration `ProcessItemStr`.
- Dependencies: sorter stream, dumpstate event type, `base::StringView`, and status support.
- Integration role: importer-side adapter that turns textual battery history into sortable events for later parsing.
- Risks: header exposes `current_timestamp_ms_` without initialization in the visible definition; this matches a real correctness concern unless zeroed elsewhere. `ProcessItemStr` is declared but not implemented/used in the provided `.cc`, suggesting stale API surface.
- Study notes: comments clarify the time conversion boundary: `SendToSorter` converts source event timestamps into trace timestamps after clock mapping.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_bugreport_reader.cc`
- Purpose: parser/orchestrator for Android `bugreport.zip` archives, combining bugreport text parsing with persistent logcat extraction.
- Important symbols: helper predicates `IsBugReportFile`, `IsLogFile`, `ExtractYearFromBugReportFilename`, `FindBugReportFile`; methods `Parse`, `ParseDumpstateTxt`, `ParsePersistentLogcat`.
- Dependencies: ZIP reader/files, dumpstate and log readers, trace-file tracker, clock tracker, and status helpers.
- Integration role: container-level importer that identifies the main bugreport text file, extracts its year for logcat timestamp reconstruction, parses dumpstate text first, then replays persistent logcat files in timestamp order with deduplication.
- Risks: year extraction is filename-based and comment admits new-year-crossing bugreports will be wrong. `LogFile::operator<` only compares timestamps, so equal-timestamp files are equivalent in the `std::set` ordering and one could be dropped if timestamps collide.
- Study notes: constructor forces global clock to REALTIME for bugreport parsing. Non-log zip entries still get file IDs and compressed sizes recorded even if not parsed.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_bugreport_reader.h`
- Purpose: declaration of the Android bugreport archive importer.
- Important symbols: `IsAndroidBugReport`, `Parse`, nested `BugReportFile` and `LogFile`, and private helpers for dumpstate/logcat phases.
- Dependencies: ZIP file abstraction, trace-file table IDs, status types, and `android_log_reader.h` for buffered/deduping log event types.
- Integration role: high-level entry point for zip-based Android bugreport imports.
- Risks: `LogFile` ordering only uses `timestamp`, matching the `std::set` collision concern visible in the implementation. Ownership/lifetime is straightforward via stored `unique_ptr<AndroidDumpstateReader>`.
- Study notes: separation between `BugReportFile` and `LogFile` makes the two-stage parse pipeline explicit.

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_dumpstate_event.h`
- Purpose: defines the sortable event payload emitted by Android dumpstate/battery-stats readers.
- Important symbols: `struct AndroidDumpstateEvent`, aligned to 8 bytes, with `EventType` enum and `std::string raw_event`.
- Dependencies: basic string/container includes and string-pool header, though most of the latter is not used in the visible struct.
- Integration role: compact transport object passed through `TraceSorter` streams before a later parser interprets `raw_event`.
- Risks: currently only `kBatteryStatsHistoryEvent` is defined beyond `kNull`, so expanding event coverage will require careful downstream parser updates. `raw_event` is opaque text, so parsing work is deferred and errors shift later in the pipeline.
- Study notes: comments document expected battery-history token shapes like `"+w=2"` or `"Pst=off"`, which helps interpret what downstream parsers must consume.
