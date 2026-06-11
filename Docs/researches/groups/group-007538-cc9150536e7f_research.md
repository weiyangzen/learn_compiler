## `sources/perfetto/src/trace_processor/trace_processor_context.cc`
- Purpose: builds and clones `TraceProcessorContext` state across three scopes: global, per-machine, and per-trace/per-machine. It is the ownership/orchestration layer for trackers, parser-side helpers, descriptor pools, sorting, and forked contexts.
- Important symbols: `InitGlobalState`, `InitPerMachineState`, `InitPerTraceState`, `InitPerTraceAndMachineState`, `Copy*State`, `CreateSorter`, `TraceProcessorContext::ForkContextForTrace`, `DestroyParsingState`.
- Configuration behavior: `CreateSorter` maps `Config::parsing_mode` to `TraceSorter::EventHandling`, with a dev override via `dev_flags["drop-after-sort"] == "true"`.
- Dependencies: heavily couples to tracker classes (`ClockTracker`, `ProcessTracker`, `SliceTracker`, `FlowTracker`, etc.), `TraceStorage`, `TraceReaderRegistry`, `DescriptorPool`, `ClockSynchronizer`, and context pointer/forking utilities.
- Integration role: `TraceProcessorStorageImpl` and `TraceProcessorImpl` rely on this file to create the root parsing/query context and to fork isolated contexts per trace/machine while sharing selected state.
- Risks: manual split between init/copy buckets is fragile; adding a new context member requires touching multiple init/copy paths. `DestroyParsingState` preserves a small allowlist (`storage`, heap graph, clock converter, system info, descriptor pool) via manual moves, so lifecycle regressions are easy if new post-parse survivors are introduced.

## `sources/perfetto/src/trace_processor/trace_processor_impl.cc`
- Purpose: main trace-processor implementation that layers SQL/query/metrics/summarization/plugin behavior on top of `TraceProcessorStorageImpl`.
- Important symbols: constructor plugin bootstrap, `NotifyEndOfFile`, `CacheBoundsAndBuildTable`, `ExecuteQuery`, `RegisterSqlPackage`, `RegisterMetricImpl`, `ExtendMetricsProto`, `ComputeMetric*`, `CreateSummarizer`, `InitPerfettoSqlConnection`, `IncludeAfterEofPrelude`.
- Configuration/build flags: registers many plugins and trace readers unconditionally, with extra branches under `PERFETTO_ENABLE_WINSCOPE`, `PERFETTO_ENABLE_ETM_IMPORTER`, `PERFETTO_TP_INSTRUMENTS`, and gzip support. Metric mount-path skipping is sanitized by `SanitizeMetricMountPaths`.
- Dependencies: depends on nearly the whole TP stack: plugin registry/set, SQL engine, descriptor pools, metrics descriptors, importer modules/readers, heap/deobfuscation trackers, summary code, SQLite interruption, stdlib SQL bundles.
- Integration role: this is the runtime “composition root.” It wires plugins into `TraceReaderRegistry`, contributes dynamic proto importer modules, initializes the SQL engine, loads builtin SQL metrics/stdlib, finalizes plugin dataframes at EOF, and exposes public API operations.
- Risks: constructor is large and order-sensitive. EOF finalization has explicit staging; changing ordering can break parser/sorter/tracker cleanup or dataframe indexing. `RestoreInitialTables` reconstructs the SQL connection and assumes registered object counts are stable. Metric registration logic enforces root-field uniqueness only by name/path maps, so conflicts are surfaced late.

## `sources/perfetto/src/trace_processor/trace_processor_impl.h`
- Purpose: declares `TraceProcessorImpl` as the concrete `TraceProcessor` plus `TraceProcessorStorageImpl` implementation.
- Important symbols: public overrides for parse/query/metrics/metatrace/summarizer APIs; private helpers `RegisterMetricImpl`, `IsRootMetricField`, `CacheBoundsAndBuildTable`, `InitPerfettoSqlConnection`, `IncludeAfterEofPrelude`; nested `InitPerfettoSqlConnectionArgs`.
- State layout: stores immutable `config_`, plugin instances/dataframes, SQL engine, metrics descriptor pool, registered SQL packages, metric maps, interruption flag, EOF/bounds bookkeeping, and summarizer id counter.
- Dependencies: exposes direct coupling to `PerfettoSqlConnection`, plugin APIs, `TraceProcessorContext`, `TraceStorage`, descriptor utilities, and `metrics::SqlMetricFile`.
- Integration role: header makes the implementation’s ownership model explicit, especially that query execution, metric registration, and table restoration all operate against a rebuildable SQL connection over shared storage/context.
- Risks/study notes: comments explain critical invariants: `registered_sql_packages_` is a `list` for stable string storage, `query_interrupted_` must be atomic due to signal-handler use, and cached bounds avoid recomputation over finalized dataframes.

## `sources/perfetto/src/trace_processor/trace_processor_shell.cc`
- Purpose: CLI frontend for trace processor. It supports both the newer subcommand model and the legacy flat-flag interface, translating classic flags into subcommand invocations.
- Important symbols: `CommandLineOptions`, `ParseCommandLineOptions`, `PrintSubcommandHelp`, `PrintClassicUsage`, `DefaultPlatformInterface`, `TraceProcessorShell::Run`, `TraceProcessorShellMain`.
- Configuration/build flags: HTTP support is gated by `PERFETTO_TP_HTTPD`; signal/header/platform behavior varies by OS macros. Many CLI options map to runtime parser/SQL config such as `--full-sort`, `--no-ftrace-raw`, `--dev`, `--override-stdlib`, summary flags, and metric extension flags.
- Dependencies: protobuf text parsing headers, shell subcommand classes, RPC/httpd/stdiod backends, trace loading helpers, metatrace parsing, symbolizer DB hooks, and base getopt/string/file/version utilities.
- Integration role: dispatches to shell subcommands, creates/loads `TraceProcessor`, prepares metric-extension descriptor pools for subcommands, and preserves backward compatibility by synthesizing argv for the new parser.
- Risks: dual CLI systems increase maintenance cost and ambiguity. The code explicitly works around non-GNU `getopt` behavior on Windows by ordering synthesized flags before positional mode arguments. Help/version/error paths use `exit`, so this file is more process-oriented than library-friendly.

## `sources/perfetto/src/trace_processor/trace_processor_shell_main.cc`
- Purpose: tiny executable entrypoint delegating `main` to `TraceProcessorShellMain`.
- Important symbols: only `main`.
- Dependencies: `perfetto/ext/trace_processor/trace_processor_shell.h`.
- Integration role: isolates shell library logic from the binary wrapper.
- Risks/study notes: minimal surface; any startup behavior changes should generally happen in `trace_processor_shell.cc`, not here.

## `sources/perfetto/src/trace_processor/trace_processor_storage.cc`
- Purpose: thin public wrapper for storage-only trace parsing API.
- Important symbols: `TraceProcessorStorage::CreateInstance`, destructor, and `Parse(std::unique_ptr<uint8_t[]>, size_t)` convenience overload.
- Dependencies: `TraceProcessorStorageImpl`, `TraceBlob`, `TraceBlobView`.
- Integration role: exposes a smaller API than full `TraceProcessorImpl`; converts raw owned buffers into `TraceBlobView` before delegating.
- Risks/study notes: intentionally minimal; the real behavior lives in `TraceProcessorStorageImpl`.

## `sources/perfetto/src/trace_processor/trace_processor_storage_impl.cc`
- Purpose: parsing/storage pipeline implementation without the SQL/plugin shell layer. It manages parser creation, incremental parsing, sorter flushing, EOF finalization, trace hashing, and parser-context destruction.
- Important symbols: constructor reader registration, `Parse`, `Flush`, `NotifyEndOfFile`, `OnPushDataToSorter`, `OnEventsFullyExtracted`, `DestroyContext`.
- Dependencies: `ForwardingTraceParser`, `TraceProcessorContext`, `ProtoTraceReader`, many trackers (`symbol_tracker`, `process_tracker`, `slice_tracker`, etc.), `PacketAnalyzer`, descriptor pool loading from `cfg.extra_parsing_descriptors`.
- Integration role: base class for `TraceProcessorImpl`; provides the shared parse/finalization lifecycle used by both storage-only and full queryable TP paths.
- Risks: comments explicitly warn not to add logic to `Flush`/`NotifyEndOfFile` because `TraceProcessorImpl::NotifyEndOfFile` reorders the stages manually. Error handling is deliberately “unrecoverable” after a parse failure. Hash-derived UUID metadata is only based on the first 4096 bytes unless a UUID is found in-trace.

## `sources/perfetto/src/trace_processor/trace_processor_storage_impl.h`
- Purpose: declares the storage-side implementation class and its lifecycle hooks.
- Important symbols: `Parse`, `Flush`, `NotifyEndOfFile`, `OnPushDataToSorter`, `OnEventsFullyExtracted`, `DestroyContext`, `context()`.
- State/configuration: owns `trace_hash_`, `context_`, unrecoverable parse state, EOF flag, remaining hash budget, and optional `ForwardingTraceParser`.
- Dependencies: `TraceProcessorStorage`, `TraceProcessorContext`, FNV hasher, trace blob view.
- Integration role: establishes the protected base state reused by `TraceProcessorImpl`.
- Risks/study notes: `context()` exposes mutable internals, so derived classes can easily create tight coupling to parsing state lifetime.

## `sources/perfetto/src/trace_processor/trace_reader_registry.cc`
- Purpose: runtime registry mapping `TraceType` to factories for `ChunkedTraceReader` implementations.
- Important symbols: `RegisterPluginTraceReader`, `RegisterFactory`, `CreateTraceReader`, internal `RequiresZlibSupport`.
- Configuration/build behavior: compressed formats are treated specially; if no reader is registered and gzip support is disabled, errors mention missing zlib support rather than generic unsupported type.
- Dependencies: `TraceProcessorContext`, `ChunkedTraceReader`, gzip utility, `TraceTypeToString`.
- Integration role: central factory used by parser startup and plugin importer registration.
- Risks: registry disallows duplicate registration via `PERFETTO_CHECK`. `RequiresZlibSupport` must stay synchronized with `TraceType` enum growth; missing cases fall through to `PERFETTO_FATAL("For GCC")`.

## `sources/perfetto/src/trace_processor/trace_reader_registry.h`
- Purpose: public declaration of the trace-reader registry abstraction.
- Important symbols: template `RegisterTraceReader<Reader>`, `RegisterPluginTraceReader`, `CreateTraceReader`.
- Dependencies: `base::FlatHashMap`, `base::StatusOr`, `TraceType`, forward declarations for reader/context.
- Integration role: lets core code register context-aware reader classes and lets plugins register capturing factories that ignore the creation-time context parameter.
- Risks/study notes: the plugin factory wrapper intentionally hides `TraceProcessorContext*`; plugin readers must capture whatever state they need elsewhere.

## `sources/perfetto/src/trace_processor/trace_summary/BUILD.gn`
- Purpose: GN build definition for trace-summary sources, generated descriptor, unit tests, and optional integration tests.
- Important configuration: guarded by `assert(enable_perfetto_trace_processor_sqlite)`. Optional zlib dependency is added when `enable_perfetto_zlib` is true; integration tests are gated by `enable_perfetto_integration_tests`.
- Targets: `source_set("trace_summary")`, generated descriptor target `gen_cc_trace_summary_descriptor`, `source_set("unittests")`, optional `source_set("integrationtests")`.
- Dependencies: protobuf zero-copy targets, TP util/descriptors/text conversion, SQL generator, test support, zlib.
- Integration role: packages both classic `summary.*` and newer `summarizer.*` implementations into the trace processor build.
- Risks/study notes: build file shows the summary subsystem depends on SQLite-backed TP and optionally zlib compression behavior from `summary.cc`.

## `sources/perfetto/src/trace_processor/trace_summary/summarizer.cc`
- Purpose: incremental/lazy structured-query summarizer implementation. It tracks query specs, dependency invalidation, lazy materialization into temporary TP tables/views, and exposes query metadata/results.
- Important symbols: `ExtractInnerQueryIds`, `SummarizerImpl::ShouldUseView`, `UpdateSpec`, `CollectDependencies`, `PrepareGenerator`, `MaterializeQuery`, `GenerateStandaloneSql`, `DropTableOrView`, `DropAll`, `Query`.
- Behavior/configuration: chooses `VIEW` only for simple pass-through sources without `group_by`/`order_by`; everything else materializes as `TABLE`. Query identity is based on FNV hash of raw proto bytes. Materialized names are namespaced as `_exp_mat_<summarizer-id>_<counter>`.
- Dependencies: `TraceProcessor` SQL execution, `StructuredQueryGenerator`, descriptor pool text conversion, `PerfettoSqlStructuredQuery`/`TraceSummarySpec` protos, wall-clock timing, flat hash maps.
- Integration role: backs the newer `TraceProcessor::CreateSummarizer` API and supports reusing previously materialized results via synthetic “table-source” structured queries.
- Risks: dependency extraction is manual and recursive across many proto fields; new structured-query fields can break invalidation if not added here. `PrepareGenerator` includes modules/preambles globally and caches included modules across updates, which is efficient but stateful. Errors are latched into `QueryState.error`, disabling retries unless spec changes.

## `sources/perfetto/src/trace_processor/trace_summary/summarizer.h`
- Purpose: declaration of the internal lazy summarizer implementation and its per-query state model.
- Important symbols: `SummarizerImpl`, nested `QueryState`, `ShouldUseView`, `UpdateSpec`, `Query`, and private helpers for hashing/materialization/dependency collection/cleanup.
- State model: each query tracks current/old table names, proto hash/data, dependency ids, materialization flag, view/table choice, row/schema/timing data, and generated SQL/textproto strings.
- Dependencies: public `Summarizer` interface, TP `DescriptorPool`, `TraceProcessor`, `StructuredQueryGenerator`, `base::FlatHashMap`.
- Integration role: formalizes the lazy-sync contract used by clients that repeatedly update specs and query only selected nodes.
- Risks/study notes: comments make the invalidation model explicit: changes propagate transitively through `inner_query_ids`, and cleanup is destructor-driven.

## `sources/perfetto/src/trace_processor/trace_summary/summarizer_unittest.cc`
- Purpose: unit tests for `SummarizerImpl` lazy materialization, invalidation, cleanup, naming, and view/table classification behavior.
- Important coverage areas: unchanged vs changed query rematerialization, auto-drop on removal, chained dependency propagation, nested embedded dependency propagation, deferred old-table drop, multiple summarizer coexistence, summarizer-id namespacing, destructor cleanup, `ShouldUseView` policy, table↔view transitions, pagination against views.
- Dependencies: real `TraceProcessor::CreateInstance`, `NotifyEndOfFile` for SQL-engine init, pbzero builders for specs, gtest/gmock, status matchers.
- Integration role: these tests document intended semantics better than comments alone, especially lazy materialization and race-avoidance around old table lifetime.
- Risks/study notes: tests depend on TP internal tables like `slice` being queryable after `NotifyEndOfFile()` even without loading a trace, which is a useful invariant for future refactors.

## `sources/perfetto/src/trace_processor/trace_summary/summary.cc`
- Purpose: one-shot trace-summary/v2-metric computation pipeline. It parses summary specs, expands templates, generates SQL, executes shared queries, computes metric bundles/metadata, serializes output, and optionally compresses it.
- Important symbols: `ExpandMetricTemplates`, `WriteMetadata`, `GetDimensions*`, `WriteDimension`, `ValidateInternedDimensionSpecs`, `WriteInternedDimensionBundles`, `CreateQueriesAndComputeMetrics`, public `Summarize`.
- Configuration/build behavior: supports binary or textproto summary specs; output can be binary proto or textproto; optional zlib compression is guarded by `PERFETTO_ZLIB`.
- Dependencies: `StructuredQueryGenerator`, descriptor/textproto utilities, summary and structured-query pbzero schemas, Murmur hashing, TP iterator/SQL APIs, zlib.
- Integration role: this is the older “compute summary now” path used by `TraceProcessorImpl::Summarize`, distinct from the interactive/lazy `SummarizerImpl`.
- Risks: schema validation is strict and runtime-driven; mismatched dimension types/columns or duplicate bundle definitions fail late during execution. Temporary shared-query tables are created then dropped manually; cleanup after failure relies on the final drop loop running.

## `sources/perfetto/src/trace_processor/trace_summary/summary.h`
- Purpose: declaration of the one-shot summary API implementation.
- Important symbols: `summary::Summarize`.
- Dependencies: `TraceProcessor`, basic types carrying computation/spec/output options, descriptor pool.
- Integration role: narrow bridge between TP public API and `summary.cc`.
- Risks/study notes: no policy here; all semantics are in `summary.cc`, so changes to summarization behavior will not be visible from the header alone.
