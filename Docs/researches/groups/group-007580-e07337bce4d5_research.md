## `sources/perfetto/ui/src/components/widgets/sql/table/menus/select_column_menu.ts`
- Purpose: Mithril popup menu for adding/selecting SQL table columns, including async-loaded column lists, nested derived-column submenus, and optional per-column nested actions.
- Important symbols: `SelectColumnMenuAttrs` supports static or async `columns`, `primaryColumn`, `existingColumnIds`, `onColumnSelected`, and `columnMenu`; `onColumnSelectedClickHandler` preserves popup for mod-click multi-add; `SelectColumnMenuImpl` freezes popup size after first layout to avoid flicker; `SelectColumnMenu` owns search state and async column resolution.
- Dependencies/integration: builds `ListColumnsContext` from `filters`, `trace`, and `getSqlQuery`; uses `tableColumnId` to suppress already-selected columns except expandable derived columns; integrates with `MenuItem`, `TextInput`, `Spinner`, hotkey helpers, and recursive `SelectColumnMenu` nesting.
- Risks/study notes: async load is constructor-driven and has no cancellation/staleness guard; `uuidv4()` is regenerated every render so Enter-to-select relies on current DOM IDs; filtering is case-insensitive label matching only; derived columns bypass duplicate filtering because they are expanded rather than directly selected.

## `sources/perfetto/ui/src/components/widgets/sql/table/menus/transform_column_menu.ts`
- Purpose: defines user-facing column transforms that wrap a `TableColumn` in derived SQL expressions or specialized renderers, with menu UI for parameter entry and edit/undo.
- Important symbols: `TRANSFORMS` registry encodes `apply`, `parameters`, and `requiredType`; `fromExpression` converts SQL-expression transforms into `createTableColumn` outputs; `TransformColumn` delegates almost all behavior to `args.transformed` while preserving source/metadata for undo/edit; `ConfigureTransformMenu` validates parameter inputs and applies defaults.
- Dependencies/integration: type-gates transforms via `PerfettoSqlTypes` and `typesEqual`; `print_args` returns `PrintArgsColumn`; `renderTransformColumnMenu` inserts submenu items into table header menus and calls `state.addColumn(...)` at the selected position.
- Risks/study notes: string parameters are interpolated directly into SQL fragments (`regexp_extract`, `GLOB`, `substr`) without visible escaping; transform edit UI stores local param state keyed only by parameter count; only exact type matches are accepted, so compatible-but-not-equal SQL types will not expose transforms.

## `sources/perfetto/ui/src/components/widgets/sql/table/query_builder.ts`
- Purpose: turns independent `SqlColumn`, filter, group-by, and order-by definitions into a single SQL statement while deduplicating logically identical joins.
- Important symbols: `NormalisedSqlColumn` and `NormalisedSourceTable` canonicalize table columns, expressions, and joins; `normalisedSqlColumnsEqual` compares structure plus expression output with placeholder substitution; `QueryBuilder.normalise` reuses joins when table name, join kind, and normalized constraints match; `printReference` and `printJoin` generate aliased SQL.
- Dependencies/integration: consumes `Filter`, `SqlColumn`, `SqlExpression`, and `ColumnOrderClause`; `buildSqlQuery` is the central helper later used by table state/rendering code.
- Risks/study notes: plain string columns failing `/^[A-Za-z0-9_]*$/` are treated as raw expressions and emitted without table prefix; expression equality depends on exact string output from `op`; output SQL is whitespace-heavy template text, so tests normalize spacing.

## `sources/perfetto/ui/src/components/widgets/sql/table/query_builder_unittest.ts`
- Purpose: regression coverage for SQL generation semantics and join deduplication.
- Important symbols: `normalise()` collapses whitespace for robust string comparison; tests cover basic select/filter/ordering, left vs inner joins, mixed join kinds, reused joins, nested joins, joined-column filters, multi-arg joins, and raw SQL expressions like `count()`.
- Dependencies/integration: uses `sqliteString` for quoted literals and `SourceTable` fixtures to reuse join definitions across assertions.
- Risks/study notes: tests explicitly document one debated behavior: identical join constraints with different `innerJoin` values currently create separate joins instead of upgrading/downgrading one join; no coverage here for `groupBy` or alias escaping.

## `sources/perfetto/ui/src/components/widgets/sql/table/render_cell_utils.ts`
- Purpose: shared rendering and context-menu/filter helpers for simple SQL table cells.
- Important symbols: `LegacySqlTableFilterOptions` maps human labels to SQL operators; `getStandardFilters` emits filter menu items based on runtime value type; `getStandardContextMenuItems` adds copy and filter submenus; `renderStandardCell` returns `RenderedCell` with alignment/null metadata and optional menu.
- Dependencies/integration: uses `MenuItem`, clipboard helper, `sqliteString`, `sqlValueToReadableString`, and `TableManager.filters.addFilter`.
- Risks/study notes: string filter options are intentionally minimal (`=`/`!=`) despite `glob` being defined; numeric filters interpolate raw values directly; null handling routes through `IS NULL`/`IS NOT NULL`; this is labeled “Legacy” and likely coexists with newer filter abstractions.

## `sources/perfetto/ui/src/components/widgets/sql/table/simple_column.ts`
- Purpose: minimal `TableColumn` implementation that renders a single SQL column with default formatting/context-menu behavior.
- Important symbols: `SimpleColumn.column`, `type = undefined`, `primaryColumn()`, and `renderCell()` delegating to `renderStandardCell`.
- Dependencies/integration: depends on `SqlValue`, `SqlColumn`, `TableManager`, and `render_cell_utils`.
- Risks/study notes: does not surface SQL type information, so downstream features that depend on `type` must wrap it elsewhere; `primaryColumn()` is local API only, not part of `TableColumn` interface shown here.

## `sources/perfetto/ui/src/components/widgets/sql/table/sql_column.ts`
- Purpose: core representation and identity logic for SQL columns, expressions, and join-derived columns.
- Important symbols: `SqlColumn` union, `SqlExpression`, `SourceTable`, `sqlColumnId`, `isSqlColumnEqual`, and `ColumnOrderClause`.
- Dependencies/integration: `sqlColumnId` is the stable identity used across query building, selected-column tracking, sorting, alias generation, and tests; relies on `arrayEquals` to detect the single-`id` join shorthand.
- Risks/study notes: identity is string-based, so collisions are possible if custom `id` fields overlap or expression-generated strings are ambiguous; `sqlColumnId` intentionally simplifies `joinOn: {id: ...}` cases, making IDs more readable but also encoding semantics into string formatting.

## `sources/perfetto/ui/src/components/widgets/sql/table/sql_column_unitttest.ts`
- Purpose: verifies `sqlColumnId` canonicalization across plain columns, nested joins, simplified `id` joins, and expressions.
- Important symbols: exercises both explicit and implicit `SqlExpression` IDs and join formatting edge cases like eliding `z=z` to `z`.
- Dependencies/integration: focused purely on `sql_column.ts` identity formatting.
- Risks/study notes: filename has a visible typo (`unitttest`); tests anchor current string formatting, so any future refactor of ID rendering would ripple into selection/sort/alias behavior.

## `sources/perfetto/ui/src/components/widgets/sql/table/sql_table.scss`
- Purpose: styling for SQL table layout and select-column popup.
- Important symbols/config: `.pf-sql-table__select-column-menu` is flex column with `max-height: 500px`; `.pf-sql-table__column-filter` adds popup input margins; `.pf-sql-table` and child toolbar/table classes provide full-height column layout.
- Dependencies/integration: class names match `SelectColumnMenu` and table wrapper usage in the SQL table UI.
- Risks/study notes: hardcoded popup max height and toolbar padding may constrain large menus; nested `.pf-tabs .pf-button` padding overrides indicate tight coupling to tab/button internals.

## `sources/perfetto/ui/src/components/widgets/sql/table/state.ts`
- Purpose: state machine for SQL table data loading, visible columns, sorting, filters, pagination, and SQL request construction.
- Important symbols: `ROW_LIMIT = 100`; `SqlTableState` tracks `columns`, `orderBy`, `offset`, `request`, `data`, and cached `rowCount`; `buildSqlSelectStatement` maps `TableColumn`s to aliases using `tableColumnAlias`; `reload()` handles async request churn and redraw scheduling.
- Dependencies/integration: central consumer of `buildSqlQuery`, `Filters`, `tableColumnId`, `sqlColumnId`, `Trace.engine.query`, and `raf`; emits SQL with optional module imports via `INCLUDE PERFETTO MODULE ...`.
- Risks/study notes: `reload()` guards only by `this.request !== request`, so stale row-count work can still happen; `getSelectableColumns` is buggy as written because `columns.concat(...)` result is ignored; `hideColumnAtIndex`/replacement clear sorts on removed columns but do not prune filters; count queries rerun only when filters change, not when `prefix` or imports would affect semantics.

## `sources/perfetto/ui/src/components/widgets/sql/table/state_unittest.ts`
- Purpose: validates stateful column manipulation, sorting behavior, and generated SQL request text.
- Important symbols: uses `createFakeTraceImpl({allowQueries: true})`, `createTableColumn`, and `PerfettoSqlTypes.TIMESTAMP`; tests `addColumn`, `hideColumnAtIndex`, sort precedence fallback, and initial query generation with `LIMIT 101 OFFSET 0`.
- Dependencies/integration: implicitly exercises constructor initialization path and alias generation via `SqlTableState`.
- Risks/study notes: test name `columnManupulation` is misspelled; because fake queries are allowed but not asserted, this primarily checks in-memory state transitions rather than engine results.

## `sources/perfetto/ui/src/components/widgets/sql/table/table.ts`
- Purpose: renders the interactive SQL table grid, column header menus, context menus, and loading/error overlays.
- Important symbols: `SqlTableConfig`; local `renderCell()` maps `sqlColumnId(column.display ?? column.column)` back through `state.getCurrentRequest().columns`; `AddColumnMenuItem` preserves insertion index across mod-click multi-add; `SqlTable.view()` builds `GridColumn` definitions with sort/hide/cast/transform/filter/add-column actions.
- Dependencies/integration: coordinates `SqlTableState`, `Grid`, `SelectColumnMenu`, `renderColumnFilterOptions`, `renderCastColumnMenu`, `renderTransformColumnMenu`, and optional external `addColumnMenuItems`.
- Risks/study notes: `className: 'sql-table'` does not match visible SCSS root `.pf-sql-table`; `getRenderCellContext.hasColumn` appears inverted, returning `true` when column is absent; row rendering depends on alias lookups staying consistent with `display` vs `column` choice in request building.

## `sources/perfetto/ui/src/components/widgets/sql/table/table_column.ts`
- Purpose: defines the core `TableColumn` UI abstraction plus helper identities/aliases and render-context contracts.
- Important symbols: `TableManager`, `RenderCellContext`, `ListColumnsContext`, `TableColumn` interface, `tableColumnId`, `tableColumnAlias`, `columnTitle`, and `RenderedCell`.
- Dependencies/integration: sits between SQL-level `SqlColumn`/types and UI-level rendering, menus, derived-column expansion, and table interactions.
- Risks/study notes: `tableColumnAlias` escapes non-identifier characters by char code and doubles `_`, so alias stability depends on this exact scheme; comments note `getTitle` should ideally return `m.Children`, hinting current API limits UI richness.

## `sources/perfetto/ui/src/components/widgets/sql/table/table_description.ts`
- Purpose: separates raw table metadata from resolved UI-ready column descriptions.
- Important symbols: `DerivedColumn`, `ColumnDefinition`, `SqlTableDefinition`, and `SqlTableDescription`.
- Dependencies/integration: raw definitions are consumed by higher-level resolvers not shown here, then converted into `TableColumn[]` for `SqlTableState`.
- Risks/study notes: `DerivedColumn.source.joinOn` here is `Record<string, string>`, narrower than the richer `SqlColumn` join model used elsewhere; mutability differs (`readonly` on raw definitions, mutable fields on resolved description).

## `sources/perfetto/ui/src/components/widgets/sql/table_definitions.ts`
- Purpose: opinionated built-in raw definitions for commonly used Perfetto SQL tables.
- Important symbols/config: exports `THREAD_TABLE`, `PROCESS_TABLE`, `SLICE_TABLE`, `ANDROID_LOGS_TABLE`, `SCHED_TABLE`, and `THREAD_STATE_TABLE`; embeds `imports`, `displayName`, `startsHidden`, and type metadata via `PerfettoSqlTypes`.
- Dependencies/integration: these are data-only `SqlTableDefinition`s intended to be resolved later into UI columns; several columns encode joins inline, including nested derived `upid` columns through `thread`.
- Risks/study notes: hidden columns (`cmdline`, `depth`, `parent_id`) shape default UX; `_viz_slices_for_ui_table` depends on module import `viz.slices`; inline derived columns mean raw definitions already carry nontrivial relational knowledge.

## `sources/perfetto/ui/src/components/widgets/thread.ts`
- Purpose: thread reference widgetry and SQL ID renderer registration for thread rows.
- Important symbols: `showThreadDetailsMenuItem`, `threadRefMenuItems`, `renderThreadRef`, and final `sqlIdRegistry['thread'] = createSqlIdRefRenderer(...)`.
- Dependencies/integration: integrates clipboard actions, ephemeral tabs, `ThreadDetailsTab`, `getThreadInfo`, `getThreadName`, and SQL-ref rendering infrastructure.
- Risks/study notes: `showThreadDetailsMenuItem` redundantly checks `trace === undefined` though type is non-optional; menu content is partly async-safe by capturing `name` before `onclick`.

## `sources/perfetto/ui/src/components/widgets/thread_state.ts`
- Purpose: clickable UI reference for selecting a `thread_state` SQL event.
- Important symbols: `ThreadStateRef` component calls `trace.selection.selectSqlEvent('thread_state', id, ...)`; `threadStateRef()` returns null when `state.thread` is absent.
- Dependencies/integration: uses `Anchor`, selection API, `ThreadState` model, and `Icons.UpdateSelection`.
- Risks/study notes: helper ignores `state.name` and always renders placeholder text when invoked through `threadStateRef`; no context menu or SQL-ref registry hookup is shown here.

## `sources/perfetto/ui/src/components/widgets/timestamp.ts`
- Purpose: popup timestamp widget with hover synchronization and multiple display formats.
- Important symbols: `Timestamp` component, `formatTimestamp()`, raw copy menu item, and injected `TimestampFormatMenuItem`.
- Dependencies/integration: depends on `trace.timeline` for hover cursor and format settings, `renderTimecode`, `Time.format*`, and `TimestampFormat` enum.
- Risks/study notes: `formatTimestamp` exhaustiveness is enforced with `never`; displayed time uses `timeline.toDomainTime(ts)` before formatting, while copied value is always raw trace timestamp.

## `sources/perfetto/ui/src/components/widgets/timestamp_format_menu.ts`
- Purpose: submenu for choosing global timestamp display format and custom timezone override.
- Important symbols: `TimestampFormatMenuItem`, local `renderMenuItem`, `formatTimezone`, `timezoneOffsetMap`, and nested `Custom` submenu.
- Dependencies/integration: mutates `trace.timeline.timestampFormat` and `timeline.timezoneOverride`.
- Risks/study notes: custom timezone list iterates all keys in `timezoneOffsetMap`, which may be large; changing format writes directly to mutable timeline state without any visible redraw trigger here.

## `sources/perfetto/ui/src/components/widgets/track_event_ref.ts`
- Purpose: generic clickable reference widget for selecting any track event by table and numeric ID.
- Important symbols: `TrackEventRefAttrs` and `TrackEventRef` class.
- Dependencies/integration: thin wrapper over `trace.selection.selectSqlEvent`, `Anchor`, and `Icons.UpdateSelection`; generalizes patterns used by slice/thread-state references.
- Risks/study notes: `id` is typed as `number`, unlike some other SQL IDs that use branded types/bigints elsewhere.

## `sources/perfetto/ui/src/components/widgets/treetable.scss`
- Purpose: styles a simple expandable tree table with indentation and chevron gutters.
- Important symbols/config: imports theme; chevron is an inline SVG data URI; `.pf-treetable-node.pf-collapsed` rotates the chevron; indentation comes from CSS variable `--indentation-level`.
- Dependencies/integration: coupled to DOM/class structure generated by `TreeTable`.
- Risks/study notes: fixed black chevron stroke may not adapt to themes; first-column padding strategy assumes only one hierarchical column.

## `sources/perfetto/ui/src/components/widgets/treetable.ts`
- Purpose: generic recursive Mithril tree table with collapsible rows.
- Important symbols: `ColumnDescriptor<T>`, `TreeTableAttrs<T>`, `collapsedPaths`, recursive `renderRows`, and path-based collapse helpers.
- Dependencies/integration: uses `classNames` and its paired SCSS; row identity defaults to `columns[0].getData(row)`.
- Risks/study notes: path keys are derived from displayed text, so duplicate sibling labels can collide and share collapse state; non-first columns always reset indentation to zero.

## `sources/perfetto/ui/src/core/analytics_impl.ts`
- Purpose: GA4-backed analytics implementation plus no-op fallback and referrer normalization.
- Important symbols/config: `initAnalytics(...)` gates enablement on testing/embedded/user settings/embedder analytics ID; `AnalyticsInternal` adds `addDimension` and `initialize`; `AnalyticsImpl.initialize()` injects `gtag.js`, resolves deferred dimensions, and sends manual `page_view`.
- Dependencies/integration: uses `Router.parseUrl`, `VERSION`, `getCurrentChannel`, `TraceCategories`, and browser globals `window`, `document`, `localStorage`.
- Risks/study notes: non-URL `referrer` query params are converted to synthetic `https://*.example.com/...` values; dimensions cannot be added after initialization; error logging truncation is driven by GA field limits but only documented in comments.

## `sources/perfetto/ui/src/core/app_impl.ts`
- Purpose: top-level application singleton managing global services, embedder behavior, trace lifecycle, startup settings, and trace opening flows.
- Important symbols: `AppImpl.initialize()/instance`, service fields (`omnibox`, `commands`, `pages`, `plugins`, `analytics`, `taskTracker`, etc.), `openTrace*` overloads, `openTraceAsyncLimiter`, and promise-backed registries for SQL packages/proto descriptors/macros.
- Dependencies/integration: composes many core managers, `createEmbedder`, `initAnalytics`, `loadTrace`, `featureFlags`, settings, and `TraceImpl`.
- Risks/study notes: `openTrace` deliberately serializes trace loads to avoid registry corruption; `ARRAY_BUFFER` sources defensively normalize accidental `Uint8Array` inputs; current trace may be swapped mid-`loadTrace`, which comments call out as necessary but subtle.

## `sources/perfetto/ui/src/core/cache_manager.ts`
- Purpose: browser Cache Storage helper for persisting recent trace payloads across reload/discard events.
- Important symbols/config: `TRACE_CACHE_NAME = 'cached_traces'`, `TRACE_CACHE_SIZE = 10`, lazy `Cache` opener, `cacheTrace`, `tryGetTrace`, and `deleteStaleEntries`.
- Dependencies/integration: supports `TraceSource` kinds `ARRAY_BUFFER` and `FILE` only; stores metadata in custom response headers like `x-trace-title`, `x-trace-local-only`, and `expires`.
- Risks/study notes: cache operations silently swallow most errors; expiration is set relative to upload time and also reused as “recency” for pruning oldest entries; very large files can fail cache writes silently and are detected only by a read-back check.

## `sources/perfetto/ui/src/core/channels.ts`
- Purpose: persists and exposes release-channel selection.
- Important symbols: `DEFAULT_CHANNEL`, `CHANNEL_KEY`, memoized `currentChannel`/`nextChannel`, and helpers `getCurrentChannel`, `getNextChannel`, `channelChanged`, `setChannel`.
- Dependencies/integration: uses `localStorage`; channel is consumed by analytics and likely update UI elsewhere.
- Risks/study notes: `currentChannel` is intentionally sticky for the current session while `nextChannel` affects next reload only.

## `sources/perfetto/ui/src/core/color_unittest.ts`
- Purpose: unit coverage for color conversion/manipulation helpers in `../base/color`.
- Important symbols: tests `HSLColor`, `HSLuvColor`, and `hslToRgb` for CSS string formatting, lighten/saturate bounds, alpha handling, and rough brightness thresholds.
- Dependencies/integration: validates low-level color utilities used elsewhere in UI theming.
- Risks/study notes: tests assert exact RGB strings for selected inputs, so conversion algorithm tweaks will be observable; brightness tests are intentionally coarse rather than numerically exact.

## `sources/perfetto/ui/src/core/command_manager.ts`
- Purpose: command registry/executor with typed startup-command schemas and macro support.
- Important symbols: Zod schemas `commandInvocationSchema`, `commandInvocationArraySchema`, and `macroSchema`; `StartupCommandNotAllowedError`; `parseUrlCommands`; `CommandManagerImpl` with `registerCommand`, `runCommand`, `registerMacro`, and startup allowlist enforcement.
- Dependencies/integration: uses `Registry`, `OmniboxManagerImpl`, `raf`, `STARTUP_COMMAND_ALLOWLIST_SET`, and `DisposableStack`.
- Risks/study notes: startup allowlist blocks only while `isExecutingStartupCommands` is set; macros bypass allowlist as registered macro IDs; `runCommand` schedules redraw after promise settlement but does not catch command exceptions.

## `sources/perfetto/ui/src/core/cookie_consent.scss`
- Purpose: styling for the cookie-consent banner.
- Important symbols/config: `.pf-cookie-consent` is absolutely positioned bottom-left, fixed width `550px`, dark background, local button styles, and hover state.
- Dependencies/integration: paired with `CookieConsent` Mithril component.
- Risks/study notes: fixed width and absolute positioning may be brittle on narrow viewports; nested `a` styling assumes buttons contain links.

## `sources/perfetto/ui/src/core/cookie_consent.ts`
- Purpose: cookie-consent banner shown only when analytics is enabled and user has not acknowledged.
- Important symbols: `COOKIE_ACK_KEY`, `CookieConsent.oninit()`, and `view()` with “More details” link plus local-storage-backed “OK” dismissal.
- Dependencies/integration: reads `AppImpl.instance.analytics.isEnabled()` and `localStorage`.
- Risks/study notes: consent state is only local acknowledgment, not an analytics toggle; visibility is computed once in `oninit`, so later analytics enablement changes would not re-evaluate automatically.

## `sources/perfetto/ui/src/core/dataset_search.ts`
- Purpose: searches track-backed datasets through provider-defined filter expressions and returns timestamp-sorted track-event hits.
- Important symbols: `SearchResult`, `searchTrackEvents`, `searchTracksUsingProvider`, `UnionDatasetWithLineage`, and local `indent()` SQL helper.
- Dependencies/integration: expects `SearchProvider.selectTracks()` and `getSearchFilter()`, `Track.renderer.getDataset()`, dataset schema checks via `implements`, lineage columns `__groupid`/`__partition`, and engine query iteration with `NUM/LONG/NUM_NULL`.
- Risks/study notes: result dedup key is `${id}-${track.uri}`, so same event ID on different track URIs remains distinct; when `filter.join` is present it is appended verbatim into SQL; lineage resolution currently does a linear `find()` back to `trackDatasetPairs` per resolved source dataset.

## `sources/perfetto/ui/src/core/embedder/create_embedder.ts`
- Purpose: picks an embedder implementation based on current origin.
- Important symbols/config: `createEmbedder()` returns `PerfettoUiEmbedder` for `.perfetto.dev`, `http://localhost:*`, and `http://127.0.0.1:*`, else `DefaultEmbedder`.
- Dependencies/integration: determines analytics ID, default extension server, branding, and default plugins for `AppImpl`.
- Risks/study notes: origin matching is string-based and excludes HTTPS localhost patterns in visible code.

## `sources/perfetto/ui/src/core/embedder/default_embedder.ts`
- Purpose: baseline embedder for third-party embeddings.
- Important symbols: `DefaultEmbedder` with `analyticsId`, `extensionServer`, and `brandingBadge` all `undefined`, plus `defaultPlugins`.
- Dependencies/integration: supplies conservative defaults to `AppImpl`.
- Risks/study notes: even third-party embeddings still inherit the shared default plugin list.

## `sources/perfetto/ui/src/core/embedder/default_plugins.ts`
- Purpose: canonical list of plugin IDs enabled by default.
- Important symbols/config: large exported `defaultPlugins` array plus policy comments for admitting plugins into the list.
- Dependencies/integration: consumed by both embedder implementations.
- Risks/study notes: this file is configuration-only but operationally important; order may matter for UX expectations even though no explicit semantics are shown.

## `sources/perfetto/ui/src/core/embedder/embedder.ts`
- Purpose: type contract for embedder-specific customization.
- Important symbols: `EmbedderExtensionServer`, `BrandingBadge`, and `Embedder` interface.
- Dependencies/integration: shapes what `AppImpl` can request from an embedder: analytics ID, default extension server, branding badge, and default plugin list.
- Risks/study notes: `BrandingBadge.image` is restricted to data URIs by comment, but no validator is shown here.

## `sources/perfetto/ui/src/core/embedder/perfetto_ui_embedder.ts`
- Purpose: embedder configuration for official `ui.perfetto.dev` and localhost environments.
- Important symbols/config: `analyticsId = 'G-BD89KT2P3C'`, HTTPS SSO extension server URL, and inherited `defaultPlugins`.
- Dependencies/integration: selected by `createEmbedder()` for official/dev origins.
- Risks/study notes: hardcoded internal extension-server URL is environment-sensitive; branding remains undefined even for official embedder.

## `sources/perfetto/ui/src/core/event_set.ts`
- Purpose: generic immutable event-set algebra with typed keys/events, lazy refinement (`filter/sort/union/intersect`), materialization, and dual JS/SQL expression support.
- Important symbols: core types (`Primitive`, `KeySet`, `Event`, `EventSet`, `Expr`, `Filter`, `Sort`, `Direction`); implementations (`OptimisingEventSet`, `Naive*EventSet`, `EmptyEventSet`, `ConcreteEventSet`); optimization entrypoint `optimise`; expression classes (`Var`, `Constant`, `Eq`, `Lt`, etc.); helpers `cmpFromExpr`/`cmpFromSort`.
- Dependencies/integration: uses small base helpers (`arrayEquals`, `isArrayOf`, `intersect`, `isString`) only; designed as a reusable core abstraction not yet tied to a specific dataset backend in this file.
- Risks/study notes: many refinement operations fall back to full JS materialization/sorting/filtering; comments note missing prototype optimizations; `Var.freeVariables()` always uses `Null` placeholder type; `Constant.buildQueryFragment` performs naive SQL string quoting; helper `primativeToRank` is misspelled.

## `sources/perfetto/ui/src/core/event_set_nocompile_test.ts`
- Purpose: compile-time type tests ensuring `Event` and `materialise()` typing rejects malformed usage.
- Important symbols: `@ts-expect-error` cases for missing keys, extra keys, and invalid materialization schemas.
- Dependencies/integration: exercises public generic types from `event_set.ts`.
- Risks/study notes: this file is intended not to compile cleanly under normal rules; value is in TypeScript checker behavior, not runtime execution.

## `sources/perfetto/ui/src/core/event_set_unittest.ts`
- Purpose: runtime unit tests for `EventSet` behavior and sort comparators.
- Important symbols: covers `EmptyEventSet`, `ConcreteEventSet`, unions/intersections, filtering with `eq(v(...), c(...))`, ascending/descending sorts, and cross-type ordering rules in `cmpFromExpr`/`cmpFromSort`.
- Dependencies/integration: validates semantics documented in `event_set.ts`, especially null/number/bool/bigint/string ordering and equality coercions like `1 == true`.
- Risks/study notes: tests intentionally codify JS-loose equality behavior inside comparators, which may surprise consumers expecting strict SQL-like typing.

## `sources/perfetto/ui/src/core/fake_trace_impl.ts`
- Purpose: testing utility for bootstrapping `AppImpl` once and constructing a minimal `TraceImpl` backed by a fake engine.
- Important symbols: `initializeAppImplForTesting`, `createFakeTraceImpl`, `FakeEngine`, and `FakeTraceImplArgs.allowQueries`.
- Dependencies/integration: wires in `SettingsManagerImpl`, `InMemoryStorage`, startup-command schemas, timeline defaults, and `TraceImpl`.
- Risks/study notes: `FakeEngine.rpcSendRequestBytes` throws unless `allowQueries` is true, catching accidental query execution in tests; singleton `AppImpl` init is guarded by module-level `appImplInitialized`.

## `sources/perfetto/ui/src/core/feature_flags.ts`
- Purpose: persistent feature-flag registry with local overrides.
- Important symbols: internal `Flags` manager, `FlagImpl`, `FlagsForTesting`, and exported singleton `featureFlags`; overrides are stored as `OverrideState.TRUE/FALSE` only.
- Dependencies/integration: uses `zod` to validate persisted override maps and `LocalStorage('perfettoFeatureFlags')` for storage.
- Risks/study notes: dev-only flags are hidden unless hostname is localhost/loopback; invalid persisted data is silently ignored; comments explicitly forbid imports to avoid static initialization order issues.

## `sources/perfetto/ui/src/core/feature_flags_unittest.ts`
- Purpose: verifies flag registration, duplicate rejection, override persistence/reset, and corrupt-store handling.
- Important symbols: `TestFlagStore` mock and `FlagsForTesting`.
- Dependencies/integration: covers only storage/override semantics, not UI exposure.
- Risks/study notes: persistence test shows saved override state wins over new default values/descriptions on reload.

## `sources/perfetto/ui/src/core/flow_manager.ts`
- Purpose: manages flow arrows/connections for selected slices or selected areas, including query generation, focus cycling, and async-track depth correction.
- Important symbols: feature flag `SHOW_INDIRECT_PRECEDING_FLOWS_FLAG`; `FlowManager.queryFlowEvents()`; `sliceSelected()` and `areaSelected()` SQL builders; focus state `_focusedFlowIdLeft/_Right`; `findAnotherFlowExcept()`.
- Dependencies/integration: uses `Engine`, `TrackManager`, `SelectionManager`, `featureFlags`, `asSliceSqlId`, query-result decoders, and `experimental_slice_layout` for async-track layout depth repair.
- Risks/study notes: visible typo in license comment (“may not use size file”); `updateFlows()` appears to clear connected flows in the non-area branch after already handling `track_event`, likely wiping slice-selected flows; SQL is built via string interpolation with selected IDs/timestamps; async-track fixup is intentionally described as a hack pending TracksV2.

## `sources/perfetto/ui/src/core/flow_types.ts`
- Purpose: shared types and helpers for flow visualization.
- Important symbols: `Flow`, `FlowPoint`, `FlowDirection`, `ALL_CATEGORIES`, and `getFlowCategories()`.
- Dependencies/integration: consumed by `FlowManager` and likely rendering layers elsewhere.
- Risks/study notes: `getFlowCategories()` uses flow-level category if present, otherwise unions begin/end slice categories, preserving split-by-comma semantics.

## `sources/perfetto/ui/src/core/in_memory_storage.ts`
- Purpose: trivial in-memory `Storage` implementation for tests or ephemeral state.
- Important symbols: `InMemoryStorage.load()` and `save()`.
- Dependencies/integration: used by test bootstrapping in `fake_trace_impl.ts`.
- Risks/study notes: `save()` replaces the stored object reference wholesale rather than cloning.

## `sources/perfetto/ui/src/core/initial_page_manager.ts`
- Purpose: priority-based collector for initial-page route suggestions.
- Important symbols: `Suggestion` shape, `InitialPageManagerImpl.suggest()`, and `getWinner()`.
- Dependencies/integration: relies on `Disposable` cleanup to withdraw suggestions; tie-breaker is earliest registration (`seq`).
- Risks/study notes: uses a `Set<Suggestion>` of object identities, so duplicate route/priority registrations remain distinct until individually disposed.

## `sources/perfetto/ui/src/core/live_reload.ts`
- Purpose: development live-reload client using server-sent events and a feature-flagged fast-reload path.
- Important symbols: `initLiveReload()`, `reloadCSS()`, `rapidReloadFlag`, `reloadDelayed()`, `changedPaths`, and `kMinTimeBetweenDialogsMs`.
- Dependencies/integration: depends on `EventSource`, DOM stylesheet manipulation, `window.location.reload()`, and the feature-flag registry.
- Risks/study notes: CSS reload assumes a single `link[rel=stylesheet]`; JS/HTML changes batch paths and prompt via `confirm()` unless rapid reload is enabled; repeated reload prompts are throttled for 10 seconds.
