## `sources/perfetto/src/trace_processor/rpc/wasm_bridge.cc`
Purpose: thin Emscripten bridge exposing trace processor RPC entrypoints to JS/TS workers. It owns a global `Rpc` instance and a JS-sized request buffer.

Important symbols/configuration: `trace_processor_rpc_init` installs `OutOfMemoryHandler`, allocates `Rpc` and `g_req_buf`, and registers a JS callback via `SetRpcResponseFunction`; `trace_processor_on_rpc_request` forwards buffered request bytes into `Rpc::OnRpcRequest`. `EMSCRIPTEN_KEEPALIVE` makes the C exports visible. `main()` is intentionally inert so Emscripten exports `callMain`.

Dependencies/integration: depends on `src/trace_processor/rpc/rpc.h` and Emscripten runtime. JS is expected to write requests into the returned buffer and copy response bytes in its callback path.

Risks/study notes: global singleton state means no re-init isolation and no teardown path; buffer size is caller-chosen, so oversize requests rely on JS discipline; OOM handling intentionally aborts to match UI expectations.

## `sources/perfetto/src/trace_processor/shell/BUILD.gn`
Purpose: defines GN targets for the trace processor shell, its subcommand base, and one unit test target.

Important symbols/configuration: `source_set("shell")` aggregates all shell sources; optional deps are gated by `enable_perfetto_trace_processor_linenoise` and `enable_perfetto_trace_processor_httpd`; `public_deps` exposes the public trace processor API. `source_set("subcommands")` isolates shared subcommand plumbing; `source_set("unittests")` currently only builds `find_subcommand_unittest.cc`.

Dependencies/integration: shell links trace processor core, RPC transports, trace summary, symbolization/deobfuscation, metrics, traceconv, protobuf, and platform deps from `perfetto.gni`.

Risks/study notes: build flags materially change feature surface (`linenoise`, HTTP server). Shell behavior in source files must be read with these conditional deps in mind.

## `sources/perfetto/src/trace_processor/shell/common_flags.cc`
Purpose: central implementation for global CLI flags, usage formatting, config construction, trace processor setup, and trace loading.

Important symbols/configuration: `GetGlobalFlagSpecs` defines shared flags like `--dev`, SQL package overrides, metric extensions, metatrace, sorting, and trace ingestion toggles. `ParseFlags` merges subcommand and global `FlagSpec`s into `getopt_long` tables and collects positional args. `BuildConfig` maps `GlobalOptions` into `trace_processor::Config`. `SetupTraceProcessor` applies stdlib/package overrides, metric extensions, metatracing, and registered files. `LoadTraceFile` loads the trace, detects proto traces via `metadata`, optionally symbolizes/deobfuscates, calls `NotifyEndOfFile`, and prints stats.

Dependencies/integration: drives most shell subcommands; relies on platform hooks (`TraceProcessorShell_PlatformInterface`), metrics helpers, SQL package helpers, metatrace helpers, symbolizer/deobfuscator utilities, and the public `TraceProcessor` API.

Risks/study notes: flag parsing assigns synthetic numeric IDs for long-only options and must keep handler ordering aligned; symbolization/deobfuscation only run for traces whose metadata reports `"proto"`; dev-only overrides are enforced here, not at flag parse time; `atoi`-based parsing is permissive and does not validate malformed numeric inputs.

## `sources/perfetto/src/trace_processor/shell/common_flags.h`
Purpose: declarations for shared shell options and helper functions used by all subcommands.

Important symbols/configuration: `GlobalOptions` stores shared CLI state, including trace loading flags, dev flags, SQL package overrides, metric extension raw/parsed state, metatrace configuration, and help/version toggles. Declares `GetGlobalFlagSpecs`, `FormatSubcommandUsage`, `ParseFlags`, `BuildConfig`, `SetupTraceProcessor`, and `LoadTraceFile`.

Dependencies/integration: imports `metrics.h` and `subcommand.h`, exposing the shell’s common control plane to subcommand implementations.

Risks/study notes: comments document an important sequencing requirement: metric extension parsing must happen after flag parsing but before config/setup.

## `sources/perfetto/src/trace_processor/shell/convert_subcommand.cc`
Purpose: implements `convert`, a shell subcommand that forwards to the existing `traceconv` tool.

Important symbols/configuration: `GetFlags` exposes traceconv-style conversion flags (`--truncate`, `--pid`, `--java-heap`, symbol/proguard options, etc.). `Run` builds a synthetic `argv` vector from stored option fields plus positional args, then calls `traceconv::TraceconvMain`.

Dependencies/integration: wraps `perfetto/ext/traceconv/traceconv.h` instead of reimplementing conversion logic. Uses base status reporting and shared `Subcommand` interface.

Risks/study notes: this is explicitly transitional (`TODO` says inline traceconv logic later). Behavior is coupled to traceconv CLI semantics; string-backed `argv_ptrs` are only safe because `args_storage` outlives the call.

## `sources/perfetto/src/trace_processor/shell/convert_subcommand.h`
Purpose: declaration/storage for the `convert` subcommand.

Important symbols/configuration: `ConvertSubcommand` subclasses `Subcommand` and stores one field per forwarded CLI option, including multi-valued `proguard_maps_`.

Dependencies/integration: paired directly with `convert_subcommand.cc`; no additional logic here.

Risks/study notes: field layout mirrors synthetic argv generation; any new flag must be added in both `GetFlags` and `Run`.

## `sources/perfetto/src/trace_processor/shell/export_subcommand.cc`
Purpose: implements `export`, which loads a trace and writes a database export.

Important symbols/configuration: validates positional `format`, requires `sqlite`, enforces `-o FILE`, loads trace via shared helpers, then calls `ExportTraceToDatabase`.

Dependencies/integration: depends on `common_flags` for trace processor setup and on `shell_utils` for the actual export implementation.

Risks/study notes: only SQLite export is supported here; trace file is positional arg 2, so flag parsing/order matters.

## `sources/perfetto/src/trace_processor/shell/export_subcommand.h`
Purpose: declaration for the `export` subcommand.

Important symbols/configuration: only persistent state is `output_path_`.

Dependencies/integration: standard `Subcommand` interface only.

Risks/study notes: minimal wrapper; most behavior lives in `.cc`.

## `sources/perfetto/src/trace_processor/shell/find_subcommand_unittest.cc`
Purpose: unit tests for `FindSubcommandInArgs`, using a fake subcommand implementation.

Important symbols/configuration: `FakeSubcommand` is a minimal `Subcommand`; `ArgvHolder` creates mutable `argv` arrays. Tests cover empty argv, flags-only argv, unknown positional args, successful subcommand detection, skipping flag arguments, and finding subcommands after flags.

Dependencies/integration: validates shell dispatch logic in `subcommand.cc`.

Risks/study notes: tests only cover explicit `flags_with_arg`; short-option argument skipping beyond that set is not exercised here.

## `sources/perfetto/src/trace_processor/shell/interactive.cc`
Purpose: REPL implementation for interactive SQL querying and shell meta-commands.

Important symbols/configuration: optional `linenoise` path provides history/config management under `~/.config/perfetto`; fallback path uses `fgets`. `PrintQueryResultInteractively` paginates every 32 rows and formats values by `SqlValue` type. `StartInteractiveShell` handles dot-commands like `.dump`, `.read`, `.reset`, `.load-metrics-sql`, `.run-metrics`, and `.width`.

Dependencies/integration: depends on `TraceProcessor::ExecuteQuery`, metrics helpers, query-file execution, and database export helpers. Build behavior changes with `PERFETTO_TP_LINENOISE`.

Risks/study notes: non-linenoise input buffer is fixed at 1024 bytes; `.run-metrics` only works if metrics/options were injected by caller; interactive output truncates strings to column width and does not escape them.

## `sources/perfetto/src/trace_processor/shell/interactive.h`
Purpose: declares REPL entrypoint and its option bundle.

Important symbols/configuration: `InteractiveOptions` carries column width, metric output mode, extension list, metric list, and descriptor pool pointer. `StartInteractiveShell` consumes a live `TraceProcessor`.

Dependencies/integration: shared by `interactive_subcommand`, `query_subcommand`, `metrics_subcommand`, and `summarize_subcommand`.

Risks/study notes: `pool` is present but unused in visible `interactive.cc`; likely carried for broader metrics-related context.

## `sources/perfetto/src/trace_processor/shell/interactive_subcommand.cc`
Purpose: default shell mode that opens an interactive SQL REPL on a loaded trace.

Important symbols/configuration: only subcommand-specific flag is `--wide`, doubling default column width. `Run` requires a trace file, builds/setup trace processor, loads trace, optionally installs a SIGINT handler calling `InterruptQuery`, starts the shell, then writes metatrace if configured.

Dependencies/integration: reuses `common_flags`, `interactive`, and `metatrace` helpers.

Risks/study notes: signal handler stores a static raw pointer to `TraceProcessor`; safe only for this process model. Metatrace write happens after REPL exit, not per-query.

## `sources/perfetto/src/trace_processor/shell/interactive_subcommand.h`
Purpose: declaration for `interactive`.

Important symbols/configuration: stores only `wide_`.

Dependencies/integration: standard `Subcommand` shape.

Risks/study notes: behavior is mostly in `.cc`.

## `sources/perfetto/src/trace_processor/shell/metatrace.cc`
Purpose: parses metatrace category strings and optionally serializes metatrace output to disk.

Important symbols/configuration: `ParseMetatraceCategories` lowercases comma-separated tokens and maps them to `MetatraceCategories` bits, with `"all"`/`"*"` special handling. `MaybeWriteMetatrace` disables metatracing, reads serialized bytes, opens target file with `0600`, and writes all bytes.

Dependencies/integration: used by common flag setup and multiple subcommands on exit or signal handling.

Risks/study notes: unknown category causes `exit(1)` rather than returning a status; write path returns generic errors without `errno` detail.

## `sources/perfetto/src/trace_processor/shell/metatrace.h`
Purpose: declarations for metatrace parsing and writing helpers.

Important symbols/configuration: exposes `ParseMetatraceCategories` and `MaybeWriteMetatrace`.

Dependencies/integration: imported widely across shell code.

Risks/study notes: namespace is `perfetto::trace_processor`, not `shell`, matching its cross-subcommand utility role.

## `sources/perfetto/src/trace_processor/shell/metrics.cc`
Purpose: helper layer for deprecated v1 metrics: parsing extension paths, loading SQL/protos, extending descriptor pools, and emitting metric results.

Important symbols/configuration: `MetricExtension` normalizes trailing slashes. `RegisterMetric` loads a `.sql` file into `TraceProcessor::RegisterMetric` under `shell/`. `ExtendMetricsProto` parses a `.proto`, builds a `FileDescriptorSet`, extends both the local pool and trace processor. `RunMetrics` emits binary proto, JSON, text proto, or nothing. Extension helpers parse `disk@virtual`, reject duplicates, and load `protos/` before `sql/`. `PopulateDescriptorPool` seeds the pool from built-in descriptor blobs while skipping overridden prefixes. `LoadMetrics` treats names without extensions as builtins, otherwise expects sibling `.proto` and `.sql`.

Dependencies/integration: tightly coupled to protobuf parser APIs, built-in metric descriptors, and trace processor metric registration APIs.

Risks/study notes: `ParseToFileDescriptorProto` ignores parser success return and always returns `OkStatus`; some callers also ignore its return. Error text still says `--metric-extension-dir` while the actual flag in `common_flags` is `--metric-extension`. File-path heuristics assume paired `.proto`/`.sql` naming.

## `sources/perfetto/src/trace_processor/shell/metrics.h`
Purpose: declarations for v1 metrics helpers and data types.

Important symbols/configuration: `MetricV1OutputFormat`, `MetricNameAndPath`, `MetricExtension`, plus loader/runner/pool functions.

Dependencies/integration: included by common flags, interactive mode, and metrics subcommand.

Risks/study notes: public surface is broad; most v1 metrics orchestration is here rather than in the subcommand itself.

## `sources/perfetto/src/trace_processor/shell/metrics_subcommand.cc`
Purpose: implements deprecated `metrics` subcommand for v1 metrics.

Important symbols/configuration: flags include `--run`, `--pre`, `--output`, `--post-query`, `--perf-file`, `-i`. `Run` requires `--run` and trace file, loads trace, optionally runs a pre-query, loads/registers metrics, chooses output format, runs metrics, optionally runs post-query, writes perf timing, optionally opens interactive shell, and writes metatrace.

Dependencies/integration: depends on shared config/setup/load logic, `metrics.cc`, `query.cc`, `interactive.cc`, and `metatrace.cc`.

Risks/study notes: assumes `ctx.global->metric_descriptor_pool` was pre-populated elsewhere; if absent, `PERFETTO_CHECK` aborts. Default output is text proto.

## `sources/perfetto/src/trace_processor/shell/metrics_subcommand.h`
Purpose: declaration for `metrics`.

Important symbols/configuration: stores CLI arguments and `interactive_` toggle.

Dependencies/integration: simple state holder for `.cc`.

Risks/study notes: no validation here; format parsing is string-based in implementation.

## `sources/perfetto/src/trace_processor/shell/query.cc`
Purpose: shared helpers for executing SQL, materializing results, printing CSV, and writing timing data.

Important symbols/configuration: `ExtractQueryResult` materializes `Iterator` output into strings, quoting strings and null markers; `PrintQueryResultAsCsv` writes a simple quoted-header CSV; `RunQueriesWithoutOutput` rejects statements that produce output; `RunQueriesAndPrintResult` enforces that only the final statement produces rows, materializes before timing ends, and prints CSV; `PrintPerfFile` writes load/run nanoseconds as `t_load,t_run`.

Dependencies/integration: called by query/summarize/interactive flows. Depends on `Iterator` metadata like `StatementCount()` and `StatementWithOutputCount()`.

Risks/study notes: CSV output is not escaped beyond surrounding quotes, so embedded quotes/commas/newlines in string values are risky; `ExtractQueryResult` logs column names to `stderr`, which is surprising for a pure helper.

## `sources/perfetto/src/trace_processor/shell/query.h`
Purpose: declarations for query helpers and the `QueryResult` materialized form.

Important symbols/configuration: `QueryResult` is a fully stringified table. Declares helpers for extract/print/run/perf-file flows.

Dependencies/integration: used by query/summarize/interactive paths.

Risks/study notes: stringified intermediate can be memory-heavy for large result sets; callers should prefer streaming only where output semantics allow it.

## `sources/perfetto/src/trace_processor/shell/query_subcommand.cc`
Purpose: implements `query`, including plain SQL execution and advanced structured-query mode backed by summary specs.

Important symbols/configuration: `IsTextproto` heuristically detects spec encoding; `LoadSpecIntoSummarizer` reads spec files, textproto-converts when needed, calls `Summarizer::UpdateSpec`, and surfaces per-query spec errors. Main `Run` resolves SQL source from positional arg, `-f`, stdin flag, or piped stdin; loads trace; installs SIGINT query interruption; runs SQL and optional REPL/perf/metatrace. `RunStructuredQuery` loads summary specs, creates a `Summarizer`, runs a query by ID, then selects from the generated table.

Dependencies/integration: ties together trace loading, SQL execution, interactive shell, metatrace, textproto conversion, and trace summary APIs.

Risks/study notes: SQL source precedence is positional > stdin > file-read-later; structured-query mode bypasses normal SQL source logic entirely; the textproto sniffing heuristic uses printable/whitespace bytes and may misclassify edge cases.

## `sources/perfetto/src/trace_processor/shell/query_subcommand.h`
Purpose: declaration for `query`.

Important symbols/configuration: stores query source flags, structured-query state, REPL/perf toggles.

Dependencies/integration: private `RunStructuredQuery` separates advanced path.

Risks/study notes: fields reveal mutually interacting modes; implementation does the real conflict resolution.

## `sources/perfetto/src/trace_processor/shell/server_subcommand.cc`
Purpose: implements `server`, starting either stdio or HTTP RPC service around a trace processor instance.

Important symbols/configuration: flags are `--port`, `--ip-address`, `--additional-cors-origins`. `Run` parses mode and optional initial trace, builds/configures trace processor, optionally preloads trace, then constructs an `Rpc` that can recreate processor state via platform callback. `stdio` runs `RunStdioRpcServer`; `http` runs `RunHttpRPCServer` when compiled in. Signal handling interrupts queries or writes metatrace on exit.

Dependencies/integration: depends on `rpc.h`, `stdiod.h`, optional `httpd.h`, and shared shell setup helpers.

Risks/study notes: HTTP availability is build-flag-dependent; SIGINT handling differs by mode and whether metatrace is enabled; `RunHttpRPCServer` is treated as non-returning and followed by `PERFETTO_FATAL`.

## `sources/perfetto/src/trace_processor/shell/server_subcommand.h`
Purpose: declaration for `server`.

Important symbols/configuration: stores port, bind address, and comma-separated CORS origins string.

Dependencies/integration: implementation-only state carrier.

Risks/study notes: no parsing/validation in header; port is kept as string.

## `sources/perfetto/src/trace_processor/shell/shell_utils.cc`
Purpose: utility functions for colored stderr detection, trace health stats printing, and SQLite export of current processor state.

Important symbols/configuration: `StderrSupportsColors` is disabled on Windows/WASM/Chromium builds. `PrintStats` queries the `stats` table for errors/data loss and prints grouped sections through `PrintStatsSection`. `ExportTraceToDatabase` creates/truncates target DB, `ATTACH`es it, copies every table from `perfetto_tables`, rewrites view DDL from `sqlite_master`, and detaches.

Dependencies/integration: used by load path, export subcommand, and interactive `.dump`.

Risks/study notes: export sanitization only checks for `'` in output path/table names; SQL is still built by string concatenation. There is a visible bug at detach: `bool detach_has_more = attach_it.Next();` uses the wrong iterator instead of `detach_it.Next()`.

## `sources/perfetto/src/trace_processor/shell/shell_utils.h`
Purpose: declarations for shell utility helpers.

Important symbols/configuration: exposes `StderrSupportsColors`, `PrintStats`, and `ExportTraceToDatabase`.

Dependencies/integration: imported by multiple shell units.

Risks/study notes: utility boundary is broad: both UX formatting and data export live here.

## `sources/perfetto/src/trace_processor/shell/sql_packages.cc`
Purpose: loads filesystem SQL packages/stdlib overrides into the trace processor and registers arbitrary files for importers.

Important symbols/configuration: `ParsePackagePath` splits `PATH[@PKG]`. `IncludeSqlPackage` derives package name, recursively finds `.sql`, skips module paths containing `.`, reads contents, computes import keys via `sql_modules::GetIncludeKey`, groups by package, and calls `RegisterSqlPackage`. `LoadOverridenStdlib` similarly rebuilds stdlib packages with `allow_override=true`. `RegisterAllFilesInFolder` mmaps every file and registers it via `RegisterFileContent`.

Dependencies/integration: invoked from `SetupTraceProcessor` in common flags. Uses `sql_modules` naming helpers and `TraceBlob::FromMmap`.

Risks/study notes: override function name is misspelled `LoadOverridenStdlib` in API; package root inference requires a slash in the path; recursive registration includes every file in a folder for importer access, not just SQL.

## `sources/perfetto/src/trace_processor/shell/sql_packages.h`
Purpose: declarations for SQL package/stdlib/file registration helpers.

Important symbols/configuration: exposes `ParsePackagePath`, `IncludeSqlPackage`, `LoadOverridenStdlib`, `RegisterAllFilesInFolder`.

Dependencies/integration: used by common flag setup.

Risks/study notes: typo in exported function name becomes part of the internal API.

## `sources/perfetto/src/trace_processor/shell/subcommand.cc`
Purpose: implementation of subcommand discovery in argv.

Important symbols/configuration: `FindSubcommandInArgs` scans argv from index 1, skips flags, optionally skips the following token for flags listed in `flags_with_arg`, returns the first positional token matching a registered subcommand, and stops on the first non-matching positional token.

Dependencies/integration: used before full getopt parsing to distinguish default interactive mode from explicit subcommands.

Risks/study notes: only exact flag strings in `flags_with_arg` get argument skipping; combined short options or `--flag=value` forms are not handled here.

## `sources/perfetto/src/trace_processor/shell/subcommand.h`
Purpose: shared CLI abstraction for all shell subcommands.

Important symbols/configuration: `FlagSpec` models long/short flags plus a handler callback. `StringFlag` and `BoolFlag` are convenience builders. `SubcommandContext` carries platform/global state and positional args. `Subcommand` defines the interface. `FindSubcommandResult`/`FindSubcommandInArgs` support early argv scanning.

Dependencies/integration: foundational shell interface used by every subcommand and parser utility.

Risks/study notes: flag handlers are arbitrary lambdas mutating captured state; the API assumes subcommand instances retain parsing state across a run.

## `sources/perfetto/src/trace_processor/shell/summarize_subcommand.cc`
Purpose: implements `summarize`, the newer summary/metrics-v2 path.

Important symbols/configuration: `GuessSummarySpecFormat` uses extension or printable-byte sniffing. `Run` takes a trace file plus positional summary spec files, loads specs into `TraceSummarySpecBytes`, configures `TraceSummaryComputationSpec` from `--metrics-v2` and `--metadata-query`, chooses text/binary output format, calls `TraceProcessor::Summarize`, optionally runs a post-query, writes perf timing, optionally opens REPL, and writes metatrace.

Dependencies/integration: depends on trace summary public/internal types (`summary.h`), shared trace loading/query helpers, and interactive shell.

Risks/study notes: if `--post-query` is set, binary/text summary output is suppressed and only post-query output is emitted; spec detection is heuristic for non-`.pb`/`.textproto` names.

## `sources/perfetto/src/trace_processor/shell/summarize_subcommand.h`
Purpose: declaration for `summarize`.

Important symbols/configuration: stores metrics-v2 selector, metadata query ID, output format, post-query path, perf file, and interactive toggle.

Dependencies/integration: implementation-only state.

Risks/study notes: no validation here; empty `metrics_v2_` means “no built-in v2 metrics”, while `"all"` has special meaning in implementation.

## `sources/perfetto/src/trace_processor/sorter/BUILD.gn`
Purpose: GN targets for the sorter and token buffer plus their unit tests.

Important symbols/configuration: `assert(enable_perfetto_trace_processor)` prevents accidental embedder inclusion. `source_set("sorter")` contains `trace_sorter` and `trace_token_buffer`. `perfetto_unittest_source_set("unittests")` builds focused sorter/token-buffer tests.

Dependencies/integration: sorter depends on storage, parser types, stats tracking, systrace line definitions, bump allocator, and trace type helpers.

Risks/study notes: unit tests link both core storage and trace processor headers, so they exercise behavior near pipeline boundaries rather than pure standalone logic.

## `sources/perfetto/src/trace_processor/sorter/trace_sorter.cc`
Purpose: core event sorting/extraction engine for trace ingestion, including incremental extraction windows.

Important symbols/configuration: constructor captures storage/stats trackers and sorting/event handling modes. `SetSortingMode` only allows one-way transition from default to stricter mode before any event extraction. `Queue::Sort` re-sorts only the suffix known to be potentially unordered. `SortAndExtractEventsUntilAllocId` performs multi-queue merge extraction bounded by alloc ID and second-smallest queue timestamp, updates out-of-order stats, and either pushes or drops events based on `EventHandling`. Destructor discards any leftover buffered events through sinks.

Dependencies/integration: consumes `TraceTokenBuffer`, queue-local sinks, `GlobalStatsTracker`, and `TraceProcessorContext`.

Risks/study notes: incremental extraction logic assumes bursty per-queue ordering and optimizes for that rather than using a heap; out-of-order post-extraction events are dropped and only counted in stats; `token_buffer_.FreeMemory()` is opportunistic after extractions.

## `sources/perfetto/src/trace_processor/sorter/trace_sorter.h`
Purpose: full sorter API and most template logic for typed streams/sinks and event staging.

Important symbols/configuration: `SortingMode` (`kDefault`, `kFullSort`) and `EventHandling` (`kSortAndPush`, `kSortAndDrop`, `kDrop`). `TimestampedEvent` stores timestamp plus packed allocator location and JSON marker; `SlowOperatorLess` adds JSON phase/duration tie-breaking. `Queue::Append` tracks monotonic suffix boundaries using `sort_start_idx_`/`sort_min_ts_`. `Stream<T>::Push` handles negative timestamp dropping, JSON slow-sort enablement, token-buffer appends, and max-ts tracking. `NotifyFlushEvent`/`NotifyReadBufferEvent` implement windowed extraction policy.

Dependencies/integration: central glue between tokenizers and parser sinks. Uses parser types like `JsonEvent`, `TracePacketData`, `FtraceData`.

Risks/study notes: several invariants are enforced with static assertions and `PERFETTO_CHECK/DCHECK`; negative timestamps are silently dropped with stats; slow sorting is triggered globally once an `X` JSON event is seen.

## `sources/perfetto/src/trace_processor/sorter/trace_sorter_unittest.cc`
Purpose: tests sorter correctness across event types, ordering, incremental extraction, out-of-order handling, random multi-queue behavior, and sorting-mode transitions.

Important symbols/configuration: `MockSink<T>` adapts typed sink callbacks to gMock. Tests cover full sort, incremental extraction after flush/read-buffer cadence, stats increments for out-of-order pushes, randomized multi-CPU ordering, and legal/illegal `SetSortingMode` transitions.

Dependencies/integration: constructs a realistic `TraceProcessorContext` with storage, stats, machine tracker, and packet sequence state.

Risks/study notes: tests encode important behavioral contracts: incremental extraction starts only after two flushes, out-of-order events after extraction are dropped not reordered, and sorting mode cannot loosen or change after extraction.

## `sources/perfetto/src/trace_processor/sorter/trace_token_buffer.cc`
Purpose: memory-optimized storage for tokenized events awaiting sorting, with compression and interning of shared packet/blob/sequence-state data.

Important symbols/configuration: descriptor structs (`TrackEventDataDescriptor`, `TracePacketDataDescriptor`, `FtraceDataDescriptor`) bit-pack offsets and presence flags into 8 bytes. `AppendCommon`/`ExtractCommon` share packet serialization logic. Specialized `Append`/`Extract` paths variable-encode optional fields. `InternTraceBlob` reuses the same underlying `TraceBlob` with relative offsets when possible; `InternSeqState` reuses recent sequence-state pointers with a 32-entry lookback. `FreeMemory` trims allocator chunks and aligned interning queues.

Dependencies/integration: tightly coupled to `BumpAllocator`, `TraceBlobView`, `PacketSequenceStateGeneration`, and parser token structs.

Risks/study notes: code intentionally “leaks” raw pointers into intern tables until matched extraction recovers ownership; correctness depends on append/extract pairing. Relative blob offsets have a 25-bit cap; backwards offsets or large jumps force new intern entries.

## `sources/perfetto/src/trace_processor/sorter/trace_token_buffer.h`
Purpose: declaration and generic logic for compressed token storage.

Important symbols/configuration: generic `Append`, `Get`, `Extract`, `PastTheEndAllocId`, `FreeMemory`; specialized overloads for `TrackEventData`, `FtraceData`, `TracePacketData`. Maintains per-chunk intern tables for blobs and sequence states.

Dependencies/integration: used exclusively by `TraceSorter` in visible sources.

Risks/study notes: generic `Append` requires 8-byte size/alignment; type mismatches between `Append` and `Extract` are explicitly undefined behavior.

## `sources/perfetto/src/trace_processor/sorter/trace_token_buffer_unittest.cc`
Purpose: tests token buffer round-trips, sharing behavior, large-offset handling, variable-length field encoding, and continued operation after memory compaction.

Important symbols/configuration: covers `TracePacketData`, `TrackEventData`, `FtraceData` with/without `raw_ts`, multiple blobs, sequence-state reuse, many generations, and `FreeMemory`.

Dependencies/integration: creates real `TraceProcessorContext` state to produce sequence generations.

Risks/study notes: tests emphasize that interning and variable-size descriptors must not desynchronize adjacent allocations; `ExtractOrAppendAfterFreeMemory` confirms chunk erasure bookkeeping.

## `sources/perfetto/src/trace_processor/sqlite/BUILD.gn`
Purpose: GN build definition for SQLite support in trace processor plus tests and optional benchmarks.

Important symbols/configuration: `assert(enable_perfetto_trace_processor_sqlite)` gates the whole subtree. `source_set("sqlite")` includes connection/state-manager/source utilities and publicly re-exports `bindings`. Unit tests target module state manager, SQL source, and sqlite utils. Benchmarks build only when `enable_perfetto_benchmarks`.

Dependencies/integration: links SQLite itself, trace processor metatrace/core types/importers/storage, protobuf zero-copy trace descriptors, and profile builder utilities.

Risks/study notes: `bindings` are header-only but treated as a public dependency of the core SQLite layer.

## `sources/perfetto/src/trace_processor/sqlite/bindings/BUILD.gn`
Purpose: GN target for header-only SQLite wrapper/binding utilities.

Important symbols/configuration: `source_set("bindings")` lists only headers, depends on SQLite and base deps, and is visible only to `..:sqlite`.

Dependencies/integration: isolates low-level wrapper API used by the main SQLite implementation.

Risks/study notes: visibility restriction suggests these wrappers are intentionally internal, despite being fairly generic.

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_aggregate_function.h`
Purpose: template helpers for implementing SQLite aggregate functions and their per-aggregate contexts.

Important symbols/configuration: `AggregateContext<Impl>` wraps `sqlite3_aggregate_context`, constructing `Impl` on first `Step` and returning a scoped destructor wrapper for `Final`. `AggregateFunction<Impl>` defines the required `Step`/`Final` signatures plus `GetUserData`.

Dependencies/integration: thin abstraction over SQLite C API and `base::ScopedResource`.

Risks/study notes: `GetOrCreateContextForStep` assumes `sqlite3_aggregate_context` allocation succeeds; null handling is only indirect via SQLite behavior.

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_bind.h`
Purpose: convenience wrappers around `sqlite3_bind_pointer`.

Important symbols/configuration: `bind::Pointer` binds a raw typed pointer with destructor. `bind::UniquePointer` transfers ownership from `std::unique_ptr<T>` into SQLite by releasing it and reconstructing a temporary unique_ptr in the destructor lambda.

Dependencies/integration: utility for statement bindings carrying native pointers.

Risks/study notes: only pointer binding is wrapped here; name string must match retrieval type at use sites.

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_column.h`
Purpose: wrappers around `sqlite3_column_*` APIs.

Important symbols/configuration: accessors for name, count, type, int64, text, double, and `sqlite3_value*`; also includes a `BindPointer` helper that actually forwards to `sqlite3_bind_pointer`.

Dependencies/integration: uses local `sqlite::Type` enum.

Risks/study notes: `BindPointer` is oddly placed in a `column` namespace even though it is a bind operation; consumers need to know the namespace mismatch.

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_function.h`
Purpose: template contract for scalar SQLite functions with optional user data and auxdata.

Important symbols/configuration: declares required `Step` signature, `GetUserData`, `GetAuxData`, and `SetAuxData` overloads that accept either `unique_ptr` or raw pointer plus destructor.

Dependencies/integration: abstraction over `sqlite3_user_data`, `sqlite3_get_auxdata`, and `sqlite3_set_auxdata`.

Risks/study notes: despite the name `Step`, this is a scalar function wrapper, so implementers need to map SQLite terminology carefully.

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_module.h`
Purpose: template contract/factory for SQLite virtual table modules.

Important symbols/configuration: static flags describe module shape (`kType`, `kSupportsWrites`, `kDoesOverloadFunctions`, `kDoesSupportTransactions`). Declares all SQLite vtab callbacks and helper casts for module context, vtab, and cursor. `CreateModule()` builds a `sqlite3_module` with callback pointers conditionally populated from the static flags.

Dependencies/integration: central ABI bridge between C++ module implementations and SQLite’s `sqlite3_module` struct.

Risks/study notes: many methods are declared-not-defined on purpose, so missing required callbacks fail at link time; default static flag values imply create-only, writable, overload-capable modules unless overridden.

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_result.h`
Purpose: wrappers for `sqlite3_result_*` APIs.

Important symbols/configuration: exposes `Null`, `Long`, `Double`, text/blob helpers with static/transient lifetime selection, `Error`, `Value`, and pointer-result helpers including `UniquePointer`.

Dependencies/integration: shared by scalar/aggregate/window/vtab implementations.

Risks/study notes: lifetime semantics are explicit and important; misuse of `kSqliteStatic` vs `kSqliteTransient` would be a common bug area outside this header.

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_stmt.h`
Purpose: minimal wrapper around `sqlite3_reset`.

Important symbols/configuration: only `stmt::Reset`.

Dependencies/integration: utility placeholder for statement helpers.

Risks/study notes: very narrow wrapper; likely part of a broader style of namespaced SQLite shims.

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_type.h`
Purpose: local enum mapping SQLite runtime value types.

Important symbols/configuration: `sqlite::Type` mirrors `SQLITE_NULL`, `SQLITE_INTEGER`, `SQLITE_TEXT`, `SQLITE_FLOAT`, `SQLITE_BLOB`.

Dependencies/integration: used by column/value wrappers.

Risks/study notes: this only represents storage classes, not richer type affinity information.

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_value.h`
Purpose: wrappers for extracting values from `sqlite3_value*`.

Important symbols/configuration: accessors for numeric type, raw type, null test, int64, double, text, blob, byte count, and typed pointer lookup.

Dependencies/integration: shared by SQL function/module implementations.

Risks/study notes: returned text/blob pointers obey SQLite lifetimes; wrapper does not enforce copying.

## `sources/perfetto/src/trace_processor/sqlite/bindings/sqlite_window_function.h`
Purpose: prototype contract for SQLite window functions.

Important symbols/configuration: declares required static callbacks `Step`, `Inverse`, `Value`, `Final`; `Context` type alias can be overridden.

Dependencies/integration: lightweight ABI declaration only.

Risks/study notes: no helper methods here unlike scalar/aggregate wrappers, so implementations must interact with SQLite context APIs directly.

## `sources/perfetto/src/trace_processor/sqlite/committed_state_manager.h`
Purpose: shared committed-state store for per-vtab module state, decoupled from any single SQLite connection.

Important symbols/configuration: `CommittedStateManager` is a string-keyed `FlatHashMap` of `std::shared_ptr<void>`, with `Load`, `Store`, and `Erase`.

Dependencies/integration: composed into `ModuleStateManager` so committed module state can be shared across connections/databases.

Risks/study notes: type erasure means callers must manage casting discipline externally; overwrite path erases then inserts, not update-in-place.

## `sources/perfetto/src/trace_processor/sqlite/module_state_manager.cc`
Purpose: transaction/savepoint lifecycle logic for per-vtab state management.

Important symbols/configuration: `OnCommit` copies active states into `CommittedStateManager` or removes deleted tables; `OnRollback` restores committed state or drops uncommitted tables; `OnCreate` allocates/records a `PerVtabState`; `OnConnect` can cold-attach to state committed by another connection; `OnDestroy` resets active state; `OnSavepoint`, `OnRelease`, `OnRollbackTo` manage snapshot stacks; `GetState`/`GetStateByName` expose active state.

Dependencies/integration: depends on the unseen `module_state_manager.h` definitions and the shared committed-state store.

Risks/study notes: savepoint snapshots store shared pointers, so rollback is pointer-level restoration, not deep copy; cold attach behavior is important for multi-connection visibility.
