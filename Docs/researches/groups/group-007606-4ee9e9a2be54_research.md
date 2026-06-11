## `sources/perfetto/ui/src/test/independent_features.test.ts`
- Purpose: Playwright screenshot regressions for two unrelated UI behaviors: debuggable app chip rendering and trace error notification display.
- Important symbols/config: `test.describe.configure({mode: 'parallel'})`; `PerfettoTestHelper.openTraceFile`, `locateTrack`, `toggleTrackGroup`, `waitForIdleAndScreenshot`; relies on CSS selectors like `.pf-timeline-page__timeline`.
- Dependencies/integration/risk: Depends on trace fixtures and helper-driven idle detection; screenshots are sensitive to DOM/class changes, fixed clip coordinates, and exact track labels.

## `sources/perfetto/ui/src/test/json_sort_index.test.ts`
- Purpose: Verifies JSON trace metadata `sort_index` affects process/thread ordering in the viewer.
- Important symbols/config: Serial suite with shared `page`/`PerfettoTestHelper` via `beforeAll`; tests `HighPriorityProcess 100` expansion and screenshots for process/thread ordering.
- Dependencies/integration/risk: Coupled to fixture `json_sort_index_test.json` and visible ordering rather than explicit DOM assertions; failures can come from naming/order changes or screenshot drift.

## `sources/perfetto/ui/src/test/kernel_trackevent.test.ts`
- Purpose: Ensures kernel track event traces expose CPU-, kernel-, process-, and thread-scoped track groups correctly.
- Important symbols/config: Serial suite; nested use of `locateTrack` with parent locator to open `Kernel/Kernel track events`.
- Dependencies/integration/risk: Exercises hierarchical track expansion logic in the UI; brittle to label/path renames and grouping changes in track construction.

## `sources/perfetto/ui/src/test/load_and_tracks.test.ts`
- Purpose: Broad smoke/regression coverage for core viewer flows: loading, info page navigation, omnibox search, marking, track expand/collapse, and pinning.
- Important symbols/config: Serial shared page; helper methods `navigate`, `searchSlice`, `resetFocus`, `pinTrackUsingShellBtn`; keyboard shortcuts `f`, `F`, `M`; repeated screenshots of timeline/drawer.
- Dependencies/integration/risk: High integration value because it spans routing, search, details panel, keyboard handling, and track shell actions; also high brittleness because it depends on exact text, hotkeys, and timing after rapid clicking.

## `sources/perfetto/ui/src/test/local_cache_key.test.ts`
- Purpose: Confirms opening traces by URL generates distinct `local_cache_key` values and allows navigating back to a cached trace with confirmation.
- Important symbols/config: Uses direct `navigate` calls, regex extraction from `page.url()`, and `expect(cacheKey1).not.toEqual(cacheKey2)`.
- Dependencies/integration/risk: Covers URL/router/local-cache coordination rather than just rendering; fragile around URL format, cache-key encoding, and primary-button selector `.pf-button.pf-intent-primary`.

## `sources/perfetto/ui/src/test/missing_track_names.test.ts`
- Purpose: Minimal regression that a trace missing track names still loads without breaking the timeline.
- Important symbols/config: Serial suite opening `missing_track_names.pb` and taking one timeline screenshot.
- Dependencies/integration/risk: Very small test surface; catches catastrophic load/render failures but not semantic correctness of fallback naming.

## `sources/perfetto/ui/src/test/omnibox.test.ts`
- Purpose: Verifies command-palette keyboard navigation, including wraparound behavior at top and bottom of the result list.
- Important symbols/config: Uses `input[ref=omnibox]`, fills `>` to enter command mode, then steps with `ArrowUp`/`ArrowDown` and snapshots each position.
- Dependencies/integration/risk: Focused on omnibox UI state transitions; likely brittle if command ordering changes or the omnibox ref/DOM structure changes.

## `sources/perfetto/ui/src/test/perf_event.test.ts`
- Purpose: Ensures perf-event callstack tracks render and can be expanded for both process and thread callstack groups.
- Important symbols/config: Serial suite; opens `surfaceflinger 558`, then expands `Process callstacks` and `Thread 558 callstacks`.
- Dependencies/integration/risk: Exercises callstack grouping presentation over trace-derived names; sensitive to track naming and fixture structure.

## `sources/perfetto/ui/src/test/perfetto_ui_test_helper.ts`
- Purpose: Shared Playwright utility layer for Perfetto UI tests, encapsulating navigation, trace upload, idle waiting, track interactions, command execution, and screenshots.
- Important symbols/config: `navigate`, `openTraceFile`, `waitForPerfettoIdle`, `waitForIdleAndScreenshot`, `toggleTrackGroup`, `locateTrack`, `runCommand`, `searchSlice`, `getTestTracePath`; imports UI-facing types `IdleDetectorWindow` and `AppImpl`; injects testing CSS to reduce platform rendering variance.
- Dependencies/integration/risk: Central test abstraction over DOM selectors, global `self.app`, and `window.waitForPerfettoIdle`; changes here affect nearly every UI test. Study `getTestTracePath` cwd logic and screenshot masking/locator behavior first when debugging flakes.

## `sources/perfetto/ui/src/test/queries.test.ts`
- Purpose: End-to-end coverage for omnibox query mode and full query page behavior, including SQL execution, history, ID-link navigation, and selection synchronization.
- Important symbols/config: Serial suite; uses `.pf-editor div[role=textbox]`, `ControlOrMeta+Enter`, drawer/tab helpers, and `page.evaluate` to inspect `self.app.trace!.selection.selection`.
- Dependencies/integration/risk: Integrates editor, SQL engine output tables, routing to `#!/query`/`#!/viewer`, and current-selection UI. Risk points are reliance on concrete selection kind `'track_event'`, table DOM structure, and toolbar masking for screenshots.

## `sources/perfetto/ui/src/test/screenshots_track.test.ts`
- Purpose: Verifies screenshot-track hover preview tooltip contains an image and renders stably.
- Important symbols/config: Locates `Screenshots` track, computes bounding box, moves mouse to track center, waits for `.pf-cursor-tooltip img`, then asserts screenshot on the tooltip locator.
- Dependencies/integration/risk: Specifically tests hover-driven preview behavior; susceptible to tooltip timing, hover hitbox changes, and null `boundingBox()` paths.

## `sources/perfetto/ui/src/test/startup_commands_allowlist.test.ts`
- Purpose: Data-driven validation that every startup-allowlisted command has a corresponding executable UI test, plus screenshot execution coverage for each command.
- Important symbols/config: `STARTUP_COMMAND_ALLOWLIST`, `COMMAND_TEST_CASES`, `before`/`after` hooks serialized through `page.evaluate`, `pth.runCommand`, `pth.disableOmniboxPrompt`, `pth.scheduleFullRedraw`.
- Dependencies/integration/risk: Strong integration between command registry, workspace APIs, query engine, and command side effects. Main risk is maintenance drift: allowlist/test-case mismatch, shared screenshot name `after.png`, and reliance on browser-context access to `self.app.trace.workspaces` and query engine results.

## `sources/perfetto/ui/src/test/table_viewer.test.ts`
- Purpose: Comprehensive UI coverage for table viewer operations: sorting, hiding columns, filtering, adding argument columns, and “go to” actions across slice/sched/thread_state/process/thread tables.
- Important symbols/config: Helper functions `locateHeaderCells`, `locateDataCells`, `clickColumnContextMenu`, `clickCellContextMenu`; uses `pth.runCommand('org.chromium.ShowTable.*')`.
- Dependencies/integration/risk: Heavily coupled to accessible roles, menu labels, and drawer content. Good study file for table viewer UX, but fragile because small menu text or column-name changes will break many assertions/screenshots.

## `sources/perfetto/ui/src/test/track_event_description.test.ts`
- Purpose: Verifies help/description popups for several track types, including CPU scheduling, thread state, ftrace, Android logs, and TrackDescriptor descriptions.
- Important symbols/config: Shared helper `getTrackHelpButton`, parameterized test cases, hover over `.pf-track__shell` to reveal help icon.
- Dependencies/integration/risk: Covers discoverability/metadata presentation across diverse track types; brittle to icon markup and hidden-button behavior.

## `sources/perfetto/ui/src/test/track_event_ordered_tracks.test.ts`
- Purpose: Confirms three track ordering modes are rendered as expected: chronological, explicit, and lexicographic.
- Important symbols/config: Serial suite opening `track_event_ordered.pb`; expands named root groups and captures timeline screenshots.
- Dependencies/integration/risk: Regression target for ordering policy in track-event ingestion/rendering; assertions are visual only, so exact ordering bugs must be inferred from screenshot diffs.

## `sources/perfetto/ui/src/test/wattson.test.ts`
- Purpose: Exercises Wattson-specific aggregation UI for selected regions, including by-thread and by-process aggregation actions.
- Important symbols/config: Uses fixed clip region `SCREEN_CLIP`, area selection by mouse drag, `assertExists(await cpuEstimate.boundingBox())`, and button labels `Wattson by thread` / `Wattson by process`.
- Dependencies/integration/risk: Integrates selection mechanics with Wattson analysis widgets; potentially flaky because region selection coordinates and lower-half clipping are intentionally compensating for non-deterministic upper ruler rendering.

## `sources/perfetto/ui/src/test/zoom.test.ts`
- Purpose: Simple visual regression for browser CSS zoom handling.
- Important symbols/config: Sets `document.body.style.zoom` to `2.0` and `0.5`, then screenshots.
- Dependencies/integration/risk: Tiny test, but useful for layout regressions under zoom; note the `page.evaluate(...)` calls are not awaited.

## `sources/perfetto/ui/src/trace_processor/dataset.ts`
- Purpose: Defines a composable dataset abstraction over Trace Processor SQL, including source datasets, unions, schema compatibility, join/select optimization, and lineage-tracking unions.
- Important symbols/config: `Dataset` interface; `SourceDataset` with `src`, `schema`, `filter`, `select`, `joins`; `UnionDataset.create`; `UnionDatasetWithLineage.create`; helpers `mergeFilters`, `getJoinSignature`, `indent`; `MAX_SUBQUERIES_PER_UNION = 500`.
- Dependencies/integration/risk: Depends on `query_result` type lattice (`NUM`, `UNKNOWN`, `checkExtends`, `unionTypes`) and `sqlValueToSqliteString`. Key risks: `mergeFilters` assumes same filter column within a merged source group, lineage reduces possibly multiple partition columns to a single `__partition`, and join omission only understands `unique` plus explicit `select.join` references.

## `sources/perfetto/ui/src/trace_processor/dataset_unittest.ts`
- Purpose: Unit-tests SQL generation, schema inference, join elimination, filter merging, and lineage behavior of dataset abstractions.
- Important symbols/config: Covers `SourceDataset`, `UnionDataset`, `UnionDatasetWithLineage`; asserts literal SQL strings and schema/type outcomes using `NUM`, `STR`, `LONG`, nullable variants, and `UNKNOWN`.
- Dependencies/integration/risk: Tight spec for stringified SQL output, so formatting or optimization changes require synchronized test updates. Good study map for intended semantics of `dataset.ts`.

## `sources/perfetto/ui/src/trace_processor/engine.ts`
- Purpose: Core trace-processor RPC abstraction: engine interface, base request/response state machine, query streaming, metrics, metatrace, summarizer APIs, and tagged `EngineProxy`.
- Important symbols/config: `Engine`/`EngineBase`/`EngineProxy`; pending request queues per RPC kind; protobuf decode bypass for `TPM_QUERY_STREAMING`; query log ring (`QUERY_LOG_BUFFER_SIZE = 1024`); `TraceProcessorConfig`.
- Dependencies/integration/risk: Central integration point for protobuf RPC (`protos`), `ProtoRingBuffer`, and `QueryResult`. High-risk areas are sequence handling, mutable override of `protos.QueryResult.decode`, strict single-flight behavior for some RPCs, and `EngineProxy.computeMetric` returning a never-resolving promise when disposed.

## `sources/perfetto/ui/src/trace_processor/http_rpc_engine.ts`
- Purpose: Concrete `EngineBase` implementation that talks to external `trace_processor_shell --httpd` via WebSocket plus HTTP status probing.
- Important symbols/config: `HttpRpcEngine`, `HttpRpcState`, static `rpcPort = '9001'`, reconnect logic on close code `1006`, queued Blob processing, `checkConnection()` with `RPC_CONNECT_TIMEOUT_MS = 2000`.
- Dependencies/integration/risk: Depends on browser `WebSocket`, `fetchWithTimeout`, protobuf `StatusResult.decode`, and `EngineBase` response handling. Risks include fail-fast behavior on most WebSocket errors, serialized blob queue processing, and host hardcoding to `127.0.0.1`.

## `sources/perfetto/ui/src/trace_processor/perfetto_sql_type.ts`
- Purpose: Encodes PerfettoSQL type metadata, parsing from strings, equality checks, SQL/storage mapping, quantitative classification, icons, and stringification.
- Important symbols/config: `PerfettoSqlType`, `SimpleTypeKind`, `isIdType`, `typesEqual`, `underlyingSqlType`, `isQuantitativeType`, `PerfettoSqlTypes`, `SIMPLE_TYPES`, `SIMPLE_TYPE_KINDS`, `parsePerfettoSqlTypeFromString`.
- Dependencies/integration/risk: Uses `Result` wrappers from `base/result`. Notable behavior: plain `id` needs table/column context, parsing is case-insensitive by lowercasing input, and legacy aliases like `boolean`/`arg_set_id` are preserved for backward compatibility.

## `sources/perfetto/ui/src/trace_processor/perfetto_sql_type_unittest.ts`
- Purpose: Tests parsing and formatting of simple types, `ID(...)`, `JOINID(...)`, unknown types, and serialization via `perfettoSqlTypeToString`.
- Important symbols/config: Uses `okResult`/`errResult` equality assertions and mixed-case inputs to validate case-insensitive parsing.
- Dependencies/integration/risk: Acts as compatibility lock for legacy aliases and contextual plain-`id` parsing behavior.

## `sources/perfetto/ui/src/trace_processor/proto_ring_buffer.ts`
- Purpose: Incrementally tokenizes framed protobuf or fixed-size message streams with a ring buffer and fast path for already-atomic messages.
- Important symbols/config: `ProtoRingBuffer`, `ProtoTokenizationMode`, `kGrowBytes = 128 * 1024`, `kMaxMsgSize = 1 GiB`; methods `append`, `readMessage`, `tryReadMessage`.
- Dependencies/integration/risk: Used by RPC and likely binary stream consumers; correctness depends on framing assumptions. Important risk points are one-byte protobuf tag assumption in `PROTO_PREAMBLE` mode and memory growth/retention behavior when callers hold returned buffers.

## `sources/perfetto/ui/src/trace_processor/proto_ring_buffer_unittest.ts`
- Purpose: Validates fast-path zero-copy behavior, multi-message coalescing, and random fragmentation handling.
- Important symbols/config: Builds framed test messages with `protobufjs/minimal`; tests buffer identity on fast path and copied-buffer behavior on fragmented reads.
- Dependencies/integration/risk: Good reference for intended append/read contract and reproducible PRNG-based fragmentation scenarios.

## `sources/perfetto/ui/src/trace_processor/query_result.ts`
- Purpose: Implements streaming query-result decoding, typed iteration, type compatibility lattice, query error propagation, and helper conversions to `time`/`duration`.
- Important symbols/config: SQL sentinel types `NUM`, `LONG`, `STR`, nullable and `UNKNOWN`; `checkExtends`, `unionTypes`, `decodeInt64Varint`; `QueryResult`, `WritableQueryResult`, `QueryResultImpl`, `ResultBatch`, `RowIteratorImpl`, `WaitableQueryResultImpl`, `createQueryResult`.
- Dependencies/integration/risk: Deeply tied to trace processor protobuf batch layout and `protobufjs`. Risks include in-memory accumulation of all batches, iterator/runtime type mismatches throwing late, dual numeric decoding path (`number` vs `bigint`), and special handling of duplicate column names.

## `sources/perfetto/ui/src/trace_processor/query_result_unittest.ts`
- Purpose: Exhaustive tests for result decoding, nullability/type checks, duplicate columns, multi-batch behavior, wait semantics, `decodeInt64Varint`, `unionTypes`, and `checkExtends`.
- Important symbols/config: Constructs real `protos.QueryResult` batches; validates both happy-path iteration and error cases.
- Dependencies/integration/risk: This is the behavioral spec for `query_result.ts`; changing serialization assumptions or type-lattice semantics will ripple through many assertions.

## `sources/perfetto/ui/src/trace_processor/query_utils.ts`
- Purpose: Provides SQL-safe escaping helpers for literal queries, case-insensitive search globs, regex patterns, and glob patterns.
- Important symbols/config: Internal `escape` with `EscapeFlag.CaseInsensitive` and `EscapeFlag.MatchAny`; exported `escapeQuery`, `escapeSearchQuery`, `escapeRegexQuery`, `escapeGlob`.
- Dependencies/integration/risk: SQLite-specific escaping rules are encoded directly; these helpers deliberately treat search as glob-like pattern building, not parameterized SQL.

## `sources/perfetto/ui/src/trace_processor/query_utils_unittest.ts`
- Purpose: Locks escaping behavior for plain queries, search queries, and globs across quotes and special pattern characters.
- Important symbols/config: Tests exact output strings for `*`, `?`, `[`, and `'`.
- Dependencies/integration/risk: High-value because escaping regressions can become correctness or injection bugs elsewhere.

## `sources/perfetto/ui/src/trace_processor/sql_utils.ts`
- Purpose: Miscellaneous SQL helper layer for query suffix construction, SQL value rendering/escaping, nullable-number normalization, and disposable creation of temp tables/views/indexes.
- Important symbols/config: `constraintsToQuerySuffix`, `sqlValueToReadableString`, `sqlValueToSqliteString`, `createPerfettoTable/View/Index`, standard `createTable/View/Index`, `createVirtualTable`, `DisposableSqlEntity`.
- Dependencies/integration/risk: Depends on `Engine.query/tryQuery`, `sqliteString`, and async disposal conventions. Risks: `limit` is omitted when falsy, temporary names use `Math.random()`, and blob values cannot be serialized back into SQL.

## `sources/perfetto/ui/src/trace_processor/sql_utils_unittest.ts`
- Purpose: Verifies formatting of `WHERE`, `GROUP BY`, `ORDER BY`, `LIMIT`, and omission of undefined constraints.
- Important symbols/config: Uses whitespace normalization to keep tests stable against formatting changes.
- Dependencies/integration/risk: This is a small but useful contract for query-builder output ordering.

## `sources/perfetto/ui/src/trace_processor/trace_processor_32_stub.ts`
- Purpose: Throwing fallback module used when 32-bit trace processor wasm is unavailable under memory64-only builds.
- Important symbols/config: Default export is an IIFE typed as `never` that throws a targeted configuration error.
- Dependencies/integration/risk: Integration guard for Vite aliasing/build modes; runtime failure here indicates build/environment mismatch, not ordinary app logic failure.

## `sources/perfetto/ui/src/trace_processor/wasm_engine_proxy.ts`
- Purpose: `EngineBase` implementation backed by a dedicated worker running the wasm trace processor.
- Important symbols/config: `warmupWasmWorker`, idle worker reuse, shared `precompiledWasmModule`, `WasmEngineProxy` with `MessageChannel`, `assetSrc('engine_bundle.js')`, `traceProcessorWasmUrl()`.
- Dependencies/integration/risk: Depends on worker lifecycle and main-thread wasm precompilation for startup latency reduction. Risk points are worker reuse semantics, no transfer list for protobuf buffers, and termination-only disposal.

## `sources/perfetto/ui/src/trace_processor/wasm_modules.ts`
- Purpose: Single source of truth for selecting the correct trace processor JS factory and `.wasm` asset based on Memory64 support.
- Important symbols/config: Exports `TraceProcessor64`, `TraceProcessor32`, `memory64Supported()`, `traceProcessorWasmUrl()`; caches feature detection result.
- Dependencies/integration/risk: Shared by main thread and worker to keep factory/asset choice consistent. The embedded wasm bytes are a hardcoded feature probe, so this file is ABI/build-tooling relevant.

## `sources/perfetto/ui/src/traceconv/index.ts`
- Purpose: Worker entrypoint wrapping the `traceconv` wasm module to convert traces for download, opening in legacy UI, or generating pprof heap dumps.
- Important symbols/config: Message protocol kinds `ConvertTraceAndDownload`, `ConvertTraceAndOpenInLegacy`, `ConvertTraceToPprof`; `runTraceconv`; `downloadFile`, `openTraceInLegacy`, `updateStatus`, `notifyJobCompleted`.
- Dependencies/integration/risk: Uses Emscripten FS/WORKERFS, blob-mounted input `trace.proto`, and worker `postMessage` with transferable buffers. Risks include multiple trace copies, implicit FS layout assumptions under `/tmp/`, and message-kind validation done manually.

## `sources/perfetto/ui/src/types/virtual-modules.d.ts`
- Purpose: Ambient TypeScript declarations for Vite-generated virtual plugin barrel modules.
- Important symbols/config: Declares `virtual:perfetto/all_plugins` and `virtual:perfetto/all_core_plugins` default-exporting `PerfettoPluginStatic<PerfettoPlugin>[]`.
- Dependencies/integration/risk: Pure type-layer integration with Vite plugin generation; note the deliberate lack of top-level imports to preserve ambient-script behavior.

## `sources/perfetto/ui/src/types/vite.d.ts`
- Purpose: Pulls Vite client ambient types into the project so asset imports and `import.meta.*` compile cleanly.
- Important symbols/config: Triple-slash reference to `vite/client`.
- Dependencies/integration/risk: Build/type-only file; comment explains why `tsconfig.types` is avoided to preserve other ambient packages.

## `sources/perfetto/ui/src/types/vitest.d.ts`
- Purpose: Pulls Vitest globals (`test`, `expect`, `describe`, `vi`, etc.) into TS type resolution.
- Important symbols/config: Triple-slash reference to `vitest/globals`.
- Dependencies/integration/risk: Type-only integration; relies on Vitest config enabling globals.

## `sources/perfetto/ui/src/widgets/accordion.scss`
- Purpose: Styles a custom accordion built on `<details>/<summary>` with sticky headers, animated disclosure, and focus/hover states.
- Important symbols/config: Classes `.pf-accordion*`; uses `position: sticky`, `&::details-content`, `interpolate-size: allow-keywords`, transform-based toggle rotation, and theme vars like `--pf-color-background-secondary`.
- Dependencies/integration/risk: Depends on modern CSS features and browser support for `::details-content`/`interpolate-size`; likely chosen for native semantics but animation behavior may vary cross-browser.
