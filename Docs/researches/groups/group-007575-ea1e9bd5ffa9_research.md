## `sources/perfetto/ui/src/bigtrace/pages/editor_tab_view.ts`
Thin Mithril view/orchestrator for a query tab: it wires `SplitPanel`, editor toolbar, persistence toggle, limit input, warning callout, and bottom `renderResultsPanel()`. Key symbols are `EditorTabView`, `renderEditorPanel()`, and `attachAsyncDataSource()`, which rebuilds async state for history-restored tabs using `endpointStorage`, `BigtraceQueryClient`, `BigtraceAsyncDataSource`, and `QueryRunner.startPolling()`. Integration-wise it mutates `BigTraceEditorTab` directly and updates history/tab naming before dispatch; risk points are pervasive in-place state mutation, first-render side effects in `view()`, and the quote warning being heuristic-only.

## `sources/perfetto/ui/src/bigtrace/pages/endpoint_input.ts`
Renders the backend endpoint control row for settings. `renderEndpointControl()` binds a `Setting<unknown>` to `TextInput`, writes through on each DOM `oninput`, and conditionally shows a reload button when `endpointStorage.isReloadRequired()` is true. It is tightly coupled to cached endpoint consumers; study note: endpoint changes do not hot-swap all clients, so reload is part of the contract.

## `sources/perfetto/ui/src/bigtrace/pages/home_page.ts`
Defines the BigTrace landing page with two canned SQL examples, navigation buttons, and a theme toggle. Important symbols are `LMK_QUERY`, `CPU_TIME_QUERY`, `homeButton()`, `exampleQueryButton()`, and `HomePage`; example buttons stash SQL into global `queryState.initialQuery` then route to the editor. Main risk is use of singleton mutable route/query/theme state rather than URL/state serialization.

## `sources/perfetto/ui/src/bigtrace/pages/query_page.ts`
Owns the query workspace: tab strip, sidebar, history reopening, table browser, and initial example-query consumption. Core pieces are `QueryPage`, global `queryRightSidebarToggleFn`, `QueryTabsState`, `QueryRunner`, `QueryHistoryComponent`, and `sqlTablesLoader`; `view()` performs one-shot side effects for `queryState.initialQuery` and constructs `TabsTab[]` each redraw. Risks are lifecycle work inside render, UI state stored on the component instance, and many cross-module callbacks mutating shared tab objects.

## `sources/perfetto/ui/src/bigtrace/pages/query_tabs_state.ts`
Central state model for query tabs plus localStorage persistence. Important exports are `deriveTitleFromQuery()`, `makeQueryResponse()`, `BigTraceEditorTab`, and `QueryTabsState`; it creates tabs, deduplicates reopen behavior, tracks abort controllers/polling generation, and serializes a reduced tab shape under `bigtraceQueryTabs`. Integration is broad across runner/history/results; risks include ID remapping on restore, partial persistence of error-only result state, and direct mutable tab objects shared everywhere.

## `sources/perfetto/ui/src/bigtrace/pages/results_grid.ts`
Builds the results table area around `DataGrid` for both in-memory and async result sources. `renderResultsGrid()` handles async schema loading/error states, while `renderDataGrid()` derives `ColumnSchema`, link rendering for a `link` column, visible-column filtering based on `TRACE_METADATA` settings, toolbar summary, and copy-query action. Risks: column inference is weakly typed, export returns only loaded rows for async sources, and schema loading relies on `BigtraceAsyncDataSource` side effects.

## `sources/perfetto/ui/src/bigtrace/pages/results_panel.ts`
Chooses which results-body state to show: empty, running, reopen-needed, unavailable, grid, or error/table/chart tabs. Key symbols are `RunningQuerySpinner`, `renderResultsPanel()`, `renderErrorTab()`, and `renderResultsTabs()`; it derives status from `tab.execution`, `tab.materialize`, `tab.queryResult`, and `TERMINAL_STATUSES`. Risks are many UI-state condition branches and `resultsTabKey` mutation during render.

## `sources/perfetto/ui/src/bigtrace/pages/settings_card.ts`
Reusable settings-card UI with optional enable/disable toggle and helper renderer for BigTrace backend settings. `BigTraceSettingsCard` composes `Card`, `Switch`, and style classes; `renderBigTraceSettingCard()` adds validation hints for empty enabled string/string-array filters and “unlimited” hints for number settings matching a description convention. Integration depends on `Setting` metadata and `renderSetting()`; risk is business logic partially encoded in description text regexes and UI heuristics.

## `sources/perfetto/ui/src/bigtrace/pages/settings_page.ts`
Settings screen for endpoint plus backend-derived execution/metadata filters. `SettingsPage` loads settings on init, groups by display category, supports search, adds metadata reload affordances, and renders status/error callouts driven by `bigTraceSettingsStorage`. Main study note: “General” is always forced so endpoint remains reachable; risk is category logic relying on display-name rewriting and loader flags rather than normalized category objects.

## `sources/perfetto/ui/src/bigtrace/pages/status_box.ts`
Renders the async-query status strip for persistent queries. Important exports are `formatDurationS()` and `renderStatusBox()`, which read `queryStore` state, display trace/row compact counts with inline progress bars, and use `refreshAsyncStatus()` to manually sync backend status plus `BigtraceAsyncDataSource.refresh()`. Risks: direct console logging on refresh failure, progress bars assume total counts are meaningful, and refresh mutates `lastProcessedRows`/store out of band.

## `sources/perfetto/ui/src/bigtrace/query/abort_utils.ts`
Tiny helper to propagate parent aborts into child controllers. `forwardAbort()` immediately aborts if the parent is already aborted, otherwise installs a one-shot listener and returns a detacher for `finally` cleanup. Integration role is cancellation hygiene inside `QueryRunner`; risk is low, but callers must remember to invoke the detacher.

## `sources/perfetto/ui/src/bigtrace/query/bigtrace_async_data_source.ts`
`DataSource` adapter that pages BigTrace materialized results into the generic `DataGrid`. Important pieces are sort/filter alias remapping, stable filter key generation via `encodeFilters()`, `fetchMoreRows()`, `refresh()`, and `ensureResultsLoaded()`; it preserves wire strings to avoid 64-bit coercion. Integration is with `BigtraceQueryClient` and `DataGrid` model semantics; risks are export-only-loaded-window behavior, concurrent fetch suppression possibly skipping transient requested ranges, and mutable cached columns/error state.

## `sources/perfetto/ui/src/bigtrace/query/bigtrace_query_client.ts`
HTTP client for the BigTrace backend execution/history API. Key symbols are `BigtraceQueryClient`, `QueryCancelledError`, `QueryNotFoundError`, `fetchResults()`, `executeSync()`, `executeAsync()`, and `parseQueryResponse()`; requests always use CORS plus included credentials and surface backend `detail` strings when present. Integration is central across runner/history/settings; major risks are endpoint string trust, string-only row decoding conventions (`'NULL'` sentinel), and generic JSON casting without schema validation.

## `sources/perfetto/ui/src/bigtrace/query/filter_encoding.ts`
Defines the canonical JSON wire encoding for `DataGrid` filters sent to `:fetch_results`. `encodeFilters()` sorts object keys and stringifies non-string primitives to preserve equality semantics and int64 safety. This function is correctness-critical because both HTTP encoding and client-side filter change detection depend on byte-stable output.

## `sources/perfetto/ui/src/bigtrace/query/history_store.ts`
Module-level store for query history list state and active history tab. `HistoryStore` debounces refreshes, loads through `queryHistoryStorage.getAllHistory()`, interns entries in `queryStore`, and exposes `formatCompactDate()` plus `setHistoryActiveTab()`. Integration ensures sidebar survives hide/show without re-fetching; risk is global mutable singleton state shared across pages/tests.

## `sources/perfetto/ui/src/bigtrace/query/polling_controller.ts`
Async poll loop controller for materialized queries. Important methods are `start()`, `stop()`, `dropStaleQueryUuid()`, `applyStatus()`, `maybeAutoFetchProgress()`, and `finalize()`; it uses `pollGeneration` guards, query-store updates, auto-refresh on row growth, and a follow-up `getQueryExecution()` call for timing/error details. Risks: timer-based polling complexity, duplicated redraws, and success/failure finalization split across immediate and deferred code paths.

## `sources/perfetto/ui/src/bigtrace/query/query_history.ts`
Sidebar component that renders history split into “Ephemeral” and “Persistent” tabs. `QueryHistoryComponent` delegates caching/loading to `historyStore`, exposes `setHistoryActiveTab`, and renders refresh, loading, error, and empty states via `Tabs`. Integration is mostly UI glue; risk is dependence on global history store rather than props/state isolation.

## `sources/perfetto/ui/src/bigtrace/query/query_history_item.ts`
Renders one history row with open/delete actions, metadata, optional materialized-table band, and expandable/clamped SQL preview. Important symbols are `OpenQueryFn`, `ClampedQuery`, `makeFullSqlExpander()`, and `renderHistoryItem()`; first expansion lazily upgrades clipped SQL via `queryHistoryStorage.fetchFullSql()` and patches `queryStore`. Risks include module-global fetched-SQL cache, mutable instance-local expand state, and delete flow depending on modal-side local confirmation flags.

## `sources/perfetto/ui/src/bigtrace/query/query_history_storage.ts`
Boundary layer mapping backend history records into UI `QueryExecution`s. `RawQueryExecution`, `isoToEpochMs()`, `QueryHistoryStorage.client()`, `getAllHistory()`, `deleteQuery()`, and `fetchFullSql()` are the key pieces; it constructs a fresh `BigtraceQueryClient` each call so endpoint changes are honored. Risks are unschematized backend JSON and duplicated endpoint resolution logic.

## `sources/perfetto/ui/src/bigtrace/query/query_runner.ts`
Main execution/cancel/resume coordinator for query tabs. It owns a `PollingController`, creates `BigtraceQueryClient`s from `endpointStorage`, loads filters from `bigTraceSettingsStorage`, forwards lifecycle aborts with `forwardAbort()`, and routes to `runAsync()` or `runSync()` depending on `tab.materialize`. Integration role is central; risks include many side-effectful mutations on shared tab state, mixed wall-clock/performance timing sources, and sync/async result semantics diverging in subtle ways.

## `sources/perfetto/ui/src/bigtrace/query/query_state.ts`
Single global scratch object carrying `initialQuery` between routes. It exists solely so home-page example buttons can prefill the query editor. Risk is minimal but it is intentionally ephemeral and not serialized.

## `sources/perfetto/ui/src/bigtrace/query/query_store.ts`
Global in-memory store of `QueryExecution` status/metadata keyed by UUID. Important exports are `TERMINAL_STATUSES`, `statusDisplayLabel()`, `formatCompact()`, `QueryExecution`, and `QueryStore`; `mergeInto()` preserves live progress and avoids downgrading longer SQL/error strings from clipped history snapshots. Study note: this is the consistency layer between polling responses and bulk history loads; risk is silent mutable shared state with no event abstraction.

## `sources/perfetto/ui/src/bigtrace/query/sql_modules.ts`
Pure type/interface definitions for Perfetto SQL module metadata used by the stdlib browser. It defines `SqlModules`, `SqlPackage`, `SqlModule`, `SqlTable`, `SqlFunction`, `SqlTableFunction`, `SqlMacro`, and `isTableEffectivelyDisabled()`. Integration is API-shape only; risk is low, though effective disablement depends on optional per-table checks.

## `sources/perfetto/ui/src/bigtrace/query/sql_tables.ts`
Lightweight `SqlModules` implementation that fetches `stdlib_docs.json` and converts it into simple module/table/type objects without needing a live `Trace`. Key classes are `SimpleSqlColumn`, `SimpleSqlTable`, `SimpleSqlModule`, `SimpleSqlModules`, and singleton `SqlTablesLoader`; it intentionally avoids Zod parsing for CSP reasons. Risks: raw JSON is trusted structurally, `getTableColumns()` is stubbed empty, and type parsing failures surface through `unwrapResult()`.

## `sources/perfetto/ui/src/bigtrace/query/table_list.ts`
UI for browsing/searching stdlib tables and generating starter queries. `TableList` uses `FuzzyFinder`, `Accordion`, `CopyToClipboardButton`, and helper `includeStatement()`/`generateQuery()` to render table metadata, include statements, columns, and “run query” actions. Integration is with `sqlTablesLoader` output and `QueryPage.onQueryTable`; risk is query generation being naive (`SELECT ... LIMIT 1000`) and no function/macro coverage.

## `sources/perfetto/ui/src/bigtrace/router.ts`
Tiny hash-based router abstraction replacing `m.route()`. `getCurrentRoute()` parses `#!`, `setRoute()` writes it, and `initRouter()` redraws on `hashchange`. Study note: the comment documents the real reason for the custom router: portal/popup scheduling compatibility.

## `sources/perfetto/ui/src/bigtrace/routes.ts`
Static route-name constants for BigTrace pages: `/`, `/query`, and `/settings`. It is purely a namespacing module. Risk is negligible.

## `sources/perfetto/ui/src/bigtrace/settings/bigtrace_settings_service.ts`
Fetches backend-provided execution and metadata setting descriptors and maps them into local `SettingDescriptor`s with Zod schemas. Core logic lives in `toSettingDescriptor()`, `getExecutionSettings()`, `getMetadataSettings()`, `fetchSettings()`, and `getEndpoint()`; it also keeps separate abort controllers per endpoint. Risks include loose backend typing, manual JSON parsing instead of schema validation, and category/type semantics inferred from mutually exclusive backend fields.

## `sources/perfetto/ui/src/bigtrace/settings/bigtrace_settings_storage.ts`
Concrete store for backend settings plus loader delegation. `BigTraceSettingsStoreImpl` manages `SettingImpl` instances, persisted values, disabled-state storage, `buildSettingFilters()`, and reload detection by snapshotting `TRACE_ADDRESS` filters; it exposes loader-derived flags such as `isExecConfigLoading` and `metadataLoadError`. Integration-wise it is the main state backing query execution and settings UI; risks are stringifying filters for equality and using categories/options to sanitize outgoing values.

## `sources/perfetto/ui/src/bigtrace/settings/endpoint_storage.ts`
Registers the local BigTrace endpoint setting in `LocalSettingsStorage`. It uses the shared `BIGTRACE_SETTINGS_STORAGE_KEY`, Zod `string()`, default endpoint `https://brush-googleapis.corp.google.com/v1`, and marks the setting `requiresReload`. Main note: endpoint storage shares the same underlying local-storage namespace as other BigTrace settings.

## `sources/perfetto/ui/src/bigtrace/settings/setting_impl.ts`
Unified implementation of the `Setting<T>` interface used by both local and backend settings stores. `SettingImpl` validates reads with Zod, persists writes via a generic `ValueStorage`, supports optional disabled-state storage, and triggers `m.redraw()` on all mutations. Risks: equality for `isDefault` is by reference/value `===`, and redraw-on-set makes it UI-framework coupled.

## `sources/perfetto/ui/src/bigtrace/settings/settings_loader.ts`
Async orchestration layer that loads execution settings first, then metadata settings based on current filters. `SettingsLoader` tracks `loadingPhase`, load errors, deduplicates concurrent loads with `loadPromise`, and separates `loadSettings()` from `reloadMetadataSettings()`. Integration keeps the main store synchronous/testable; risks are global service dependency and partial-store states during phase transitions.

## `sources/perfetto/ui/src/bigtrace/settings/settings_storage.ts`
Generic local settings manager for BigTrace-local settings, currently including theme and endpoint backing storage. `LocalSettingsStorage` registers settings via `SettingImpl`, tracks initial values for `requiresReload`, and persists through `LocalStorage`; `settingsStorage` registers the `theme` enum defaulting to `light`. Risk is that reload detection is session-relative because `initialValues` are captured at registration time.

## `sources/perfetto/ui/src/bigtrace/settings/settings_types.ts`
Defines shared setting/domain types: `SettingCategory`, `EnumOption`, `SettingDescriptor`, `Setting`, and `SettingFilter`. These types are the contract between backend settings service, stores, widgets, and query runner. Risk is low; note that `category` on descriptors is `string | undefined`, wider than `SettingCategory`.

## `sources/perfetto/ui/src/bigtrace/settings/settings_widgets.ts`
Maps setting types to concrete Mithril form controls. `renderSetting()` handles number, string, SQL-editor string, boolean checkbox, enum select, multi-select popup, and string-array textarea, mostly committing on each keystroke to avoid redraw/blur races. Risks: textarea only commits on blur, boolean handling depends on DOM label structure, and unsupported types fall back to a raw string message.

## `sources/perfetto/ui/src/bigtrace/tsconfig.json`
TypeScript config for the BigTrace subtree. It extends `../../tsconfig.base.json`, includes local sources plus `../types/`, excludes generated code, emits to `../../out/tsc/bigtrace`, and explicitly enables `dom`, `es2021`, and interop flags. Study note: explicit `lib` override is required because the default lib set would otherwise be replaced.

## `sources/perfetto/ui/src/chrome_extension/chrome_tracing_controller.ts`
Implements the Chrome extension-side tracing control plane by bridging Perfetto UI RPCs to Chrome DevTools Protocol tracing commands. Key responsibilities include command dispatch, trace-config conversion (`convertDictKeys()`, `convertToDevToolsConfig()`, `extractChromeConfig()`), buffered stream reading, session timeout/cancellation, and fallback behavior for older Chrome versions. Risks are substantial: recursive async `readBuffers()`, dependency on allowlisted debugger access, version-gated behavior branches, and loose runtime typing around decoded proto/config JSON.

## `sources/perfetto/ui/src/chrome_extension/consumer_port_types.ts`
Declares message/response interfaces shared over the Chrome runtime port and a few type guards. `Typed`, `hasProperty()`, `isTyped()`, response interfaces, and `is*Response()` helpers are the main exports. Risk is minor, though it uses direct `hasOwnProperty` on arbitrary objects.

## `sources/perfetto/ui/src/chrome_extension/devtools_socket.ts`
`LikeSocket` adapter exposing `chrome.debugger` as a JSON-RPC transport for `noice-json-rpc`. It tracks attach state, forwards debugger events as JSON-RPC notifications, turns commands into `sendCommand()` calls, and notifies open/close listeners. Risks: callback types are loose `Function`, `removeListener()` is unimplemented, and error handling for `sendCommand()` results is minimal.

## `sources/perfetto/ui/src/chrome_extension/index.ts`
Background/service-worker entrypoint for the extension. It gates enablement to Perfetto hosts, instantiates `ChromeTracingController` on external connect, handles version requests inline, and decodes binary request payloads via `binaryDecode()`. Integration is manifest-driven; risk is global singleton controller state across connections.

## `sources/perfetto/ui/src/chrome_extension/manifest.json`
Chrome extension MV3 manifest. Important configuration: name/version, `minimum_chrome_version` `116.0.0.0`, permissions `declarativeContent` and `debugger`, service worker `chrome_extension_bundle.js`, and a restricted `externally_connectable.matches` list. Security-wise the comments highlight the main risk surface: permitting external origins to trigger browser tracing.

## `sources/perfetto/ui/src/chrome_extension/record_controller_interfaces.ts`
Defines the abstract RPC consumer-port contract used by extension tracing controllers. `RpcConsumerPort` standardizes `handleCommand()` plus response/error/status forwarding, and `Consumer` names the callbacks. It is a small architectural seam; risk is low.

## `sources/perfetto/ui/src/chrome_extension/trace_config_utils.ts`
Helpers for parsing trace config protos and version-gating Chrome feature support. `extractTraceConfig()`, `browserAboveMinimumVersion()`, `browserSupportsPerfettoConfig()`, `browserSupportsTrackEventDescriptor()`, and `hasSystemDataSourceConfig()` are the main exports. Risks include UA-string parsing fragility and the catch block assuming `e.message` exists.

## `sources/perfetto/ui/src/components/aggregation.ts`
Type-only module for aggregation panels. It defines column metadata (`ColumnDef`), chart data (`BarChartData`), and sorting info used by aggregation adapters/panels. Integration is structural and low-risk.

## `sources/perfetto/ui/src/components/aggregation_adapter.scss`
Styles for aggregation loading and compact bar-chart rendering. The SCSS defines panel bar spacing, borders, hover width behavior, and loading height fill. Risk is purely visual.

## `sources/perfetto/ui/src/components/aggregation_adapter.ts`
Adapts legacy aggregation producers into area-selection tabs backed by `SQLDataSource` and `AggregationPanel`. Key pieces are `Aggregator`/`Aggregation` contracts, `selectTracksAndGetDataset()`, `createIITable()`, and `createAggregationTab()` with `AsyncLimiter`, `SerialTaskQueue`, and controlled DataGrid state. Risks are async state races around selection changes, manual disposal of stale data sources, and reliance on dataset schema compatibility.

## `sources/perfetto/ui/src/components/aggregation_panel.ts`
Generic UI panel for showing aggregated data in a `DataGrid` plus optional bar chart and controls. It converts `ColumnDef` or pivot models into `SchemaRegistry`, wires `DataGrid` controlled state, and provides duration/percent formatting helpers. Risks are mostly around format-hint conventions and renderer/value-formatter divergence.

## `sources/perfetto/ui/src/components/checkerboard.ts`
Canvas helpers for painting “Loading...” checkerboard placeholders. `checkerboard()` fills a range and centers cached text width; `checkerboardExcept()` paints everything outside a live interval. Main note: `LOADING_TEXT_WIDTH` is cached globally per process/font assumption.

## `sources/perfetto/ui/src/components/colorizer.ts`
Centralized color selection utilities for threads, CPUs, slices, and random UI elements. Important exports include palette constants, `makeColorScheme()`, `materialColorScheme()`, `colorForThread()`, `colorForCpu()`, `randomColor()`, and `getColorForSlice()`; behavior is feature-flagged between a shared material palette and procedural HSLuv generation. Risks are UX consistency and cache/global-state coupling, not correctness-critical logic.

## `sources/perfetto/ui/src/components/colorizer_unittest.ts`
Unit tests for colorizer invariants. They verify PID-based thread color grouping, TID fallback, object identity caching, and differing CPU colors. Study note: tests target behavior contracts rather than exact color values.

## `sources/perfetto/ui/src/components/cpu.ts`
Tiny value object representing a CPU plus machine context. `Cpu.toString()` uses `maybeMachineLabel()` from public utils to append machine labeling. Integration is simple display logic; risk is negligible.

## `sources/perfetto/ui/src/components/details/add_ephemeral_tab.ts`
Helper to register and immediately show an ephemeral tab on a `Trace` tab manager. `addEphemeralTab()` builds a unique URI with `uuidv4()` and marks the tab `isEphemeral`. Risk is low; it silently no-ops if `trace.tabs` is absent.

## `sources/perfetto/ui/src/components/details/args.ts`
Recursive renderer for structured arg dictionaries. Key exports are `renderArguments()` and `hasArgs()`, with internal handling for arrays, nested objects, context-menu key copying, and URL auto-linking. Risks: rendering assumes arg trees are reasonably small, and key paths are string-built for copy/use rather than strongly modeled.

## `sources/perfetto/ui/src/components/details/process_details_tab.ts`
Implements a `Tab` showing process metadata using the generic SQL `Details` widget. `ProcessDetailsTab` constructs a `Details` schema over process fields and renders it in `DetailsShell`/`GridLayout`. Integration is straightforward; study note: the title prefers PID if supplied externally because `Details` does not expose it back.

## `sources/perfetto/ui/src/components/details/slice_args.ts`
Specializes generic arg rendering for slices by adding menu actions. `renderSliceArguments()` injects “find slices with same arg value” and “visualize argument values” commands that call into `extensions` and construct SQL filters against `args`/`slice`. Risks are mostly SQL/filter coupling and dependence on legacy extension hooks.

## `sources/perfetto/ui/src/components/details/slice_args_parser.ts`
Parses flat arg key paths like `foo.bar[0]` into tree or object structures. Main exports are `convertArgsToTree()` and `convertArgsToObject()`, with helpers for tokenizing keys, building nodes, and rejecting invalid mixed/object+value shapes during POJO conversion. Study note: tree conversion is intentionally more permissive than object conversion.

## `sources/perfetto/ui/src/components/details/slice_args_parser_unittest.ts`
Unit tests covering `slice_args_parser` behavior for nested objects, arrays, duplicate keys, sparse arrays, mixed key types, and invalid object conversion cases. These tests document the parser’s permissive tree semantics and stricter object semantics. Risk is low and coverage is focused.

## `sources/perfetto/ui/src/components/details/slice_details.ts`
Renders rich slice-detail content and supports distribution views over matching slice names. Important exports include distribution helpers (`sliceDistributionCellRenderers()`, `findSliceTrackDataset()`, `findWholeTraceSliceDataset()`, `sliceDistributionConfig()`), plus `renderDetails()` for the main UI tree. Integration spans datasets, tracks, SQL refs, duration/timestamp widgets, and distribution panels; risks are dataset-schema assumptions and scope-dependent behavior hidden behind popup menu actions.
