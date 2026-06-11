## `sources/perfetto/ui/src/plugins/org.chromium.OpenTableCommands/column_unittest.ts`
- Purpose: unit-tests `argTableColumn(...).column` ID generation through `sqlColumnId`, covering plain arg-set columns and arg-set columns with an explicit source/join.
- Important symbols: `sqlColumnId`, `argTableColumn`; expected encodings are `arg_set_id[arg1]` and `foo[x=y].arg_set_id[arg1]`.
- Integration role: locks down stable column identity formatting for SQL-table UI code, which matters for column reuse/persistence.
- Risk/study note: coverage is narrow; only one join shape (`x=y`) and one alias are exercised.

## `sources/perfetto/ui/src/plugins/org.chromium.OpenTableCommands/index.ts`
- Purpose: trace-scoped plugin that registers command-palette actions for opening common built-in SQL tables.
- Important symbols: plugin id `org.Chromium.OpenTableCommands`; command ids under `org.chromium.ShowTable.*`; table constants like `SLICE_TABLE`, `THREAD_TABLE`, `PROCESS_TABLE`.
- Dependencies: `Trace.commands.registerCommand`, `extensions.addLegacySqlTableTab`, and shared table definitions.
- Integration role: lightweight command bridge from plugin surface to legacy SQL table tab creation.
- Risk/study note: command set is hard-coded; adding/removing tables requires source edits rather than data-driven registration.

## `sources/perfetto/ui/src/plugins/org.chromium.V8/index.ts`
- Purpose: enables V8-specific tabs only when the loaded trace actually contains relevant data.
- Important symbols: plugin id `org.chromium.V8`; tab URIs `org.chromium.V8#V8RuntimeCallStatsTab` and `org.chromium.V8#V8SourcesTab`; probe methods `hasAnyRCSData` and `hasAnyV8SourceData`.
- Dependencies: `trace.engine.query`, `trace.tabs.registerTab`, `trace.tabs.addDefaultTab`, `V8RuntimeCallStatsTab`, `V8SourcesTab`, and SQL module `v8.jit`.
- Integration role: conditional feature activation avoids showing empty tabs on traces without V8 data.
- Risk/study note: every trace load performs probe queries up front; failures in module inclusion or SQL availability would block tab registration.

## `sources/perfetto/ui/src/plugins/org.chromium.V8/styles.scss`
- Purpose: styling for V8 tab loading states, percent-bar cells, and split-pane source viewer layout.
- Important selectors: `.pf-v8-loading-container`, `.pf-v8-percent-cell`, `.pf-v8-source-view`, `.pf-script-list-pane`, `.pf-v8-source-script-details`.
- Integration role: supports the runtime-call-stats grid’s inline percentage bars and the source browser’s full-height split layout.
- Risk/study note: nested selectors assume specific child class names from tab components; layout coupling is fairly tight.

## `sources/perfetto/ui/src/plugins/org.chromium.V8/v8_runtime_call_stats_tab.ts`
- Purpose: tab implementation that derives, filters, visualizes, and exports V8 runtime call stats from trace `args` attached to slices.
- Important symbols/config: `V8_RCS_SQL_SCHEMA`, `GROUP_COLORS`, `selectedGroups`, `loadData`, `updateSqlView`, `RcsJsonExporter`; the grid defaults to a pivot grouped by `v8_rcs_group` with duration/count aggregates.
- Dependencies: Mithril, `DataGrid`, `SQLDataSource`, trace `selection`, `track_kinds`, `PopupMultiSelect`, `DownloadToFileButton`, and substantial trace-processor SQL including `CREATE OR REPLACE PERFETTO VIEW v8_rcs_view`.
- Integration role: selection-sensitive analytics tab; it reacts to area/track/slice selection, creates a trace-processor view, then feeds that view into a generic SQL-backed grid.
- Risks: SQL is built via string interpolation for ids/timestamps/group names; inputs appear internal but the pattern is still brittle. Percent calculations divide by global sums and may need scrutiny for zero-total cases. Selection race handling relies on `previousSelection === selection` identity checks after async work.

## `sources/perfetto/ui/src/plugins/org.chromium.V8/v8_sources_tab.ts`
- Purpose: tab for browsing V8 JIT script sources, metadata, and per-script function listings.
- Important symbols/config: `V8_JS_SCRIPT_SCHEMA`, `V8_JS_FUNCTION_SCHEMA`, `QuerySlot`, `initialize()` creating `v8_js_script_view`, tabs `source/details/functions`, and search filter on script `name`.
- Dependencies: Mithril, `DataGrid`, `SQLDataSource`, `Editor`, `SplitPanel`, `Tabs`, `TextInput`, `Tree`, `CopyableLink`, and SQL module `v8.jit`.
- Integration role: combines one master list of scripts with lazy detail fetching for the selected script and a secondary grid filtered by `v8_js_script_id`.
- Risks: `initialize()` is fire-and-forget from the constructor; failures only leave a spinner/empty behavior path. SQL queries interpolate selected ids directly. The script list schema exposes full `source`, so careless column selection could be heavy.

## `sources/perfetto/ui/src/plugins/org.kernel.Io/index.ts`
- Purpose: plugin that materializes queued block-I/O counter tracks per device after loading `linux.block_io`.
- Important symbols: plugin id `dev.perfetto.Io`, `lookupDevices`, generated URIs `/queued_io_request_count/device_${id}`, and `CounterTrack.createMaterialized`.
- Dependencies: `Trace.engine`, `TrackNode`, `CounterTrack`, trace-processor helpers `linux_device_major_id` and `linux_device_minor_id`.
- Integration role: discovers devices from trace-processor SQL, registers one counter track per device, and groups them under a workspace summary node.
- Risk/study note: device metadata is passed around as loose `{[key: string]: number}` objects; stronger typing would make this less error-prone.

## `sources/perfetto/ui/src/plugins/org.kernel.LinuxKernelSubsystems/index.ts`
- Purpose: adds Linux-kernel subsystem visualizations, currently runtime power management (RPM) slice tracks.
- Important symbols: plugin id `org.kernel.LinuxKernelSubsystems`, dependency on `TraceProcessorTrackPlugin`, `addRpmTracks`, and summary node names `Linux Kernel` / `Runtime Power Management`.
- Dependencies: `createTraceProcessorSliceTrack`, `SLICE_TRACK_KIND`, `TrackNode`, trace-processor tables `track` and `_slice_track_summary`.
- Integration role: query-driven discovery of RPM tracks, converting trace-processor track ids into UI tracks plus workspace hierarchy.
- Risk/study note: URI names are derived from `deviceName`; odd characters or duplicate names may deserve validation.

## `sources/perfetto/ui/src/plugins/org.kernel.SuspendResumeLatency/index.ts`
- Purpose: registers a combined Suspend/Resume latency slice track and attaches a custom details panel.
- Important symbols: plugin id `org.kernel.SuspendResumeLatency`, dependencies on thread and trace-processor-track plugins, URI `/suspend_resume_latency`, and `SuspendResumeDetailsPanel`.
- Dependencies: `createTraceProcessorSliceTrack`, `TrackNode`, `SLICE_TRACK_KIND`, thread map from `ThreadPlugin`, and SQL over `track`.
- Integration role: aggregates all `suspend_resume` tracks into one UI track with computed `maxDepth` and custom event drill-down.
- Risk/study note: early exit depends on `trackIds == null`; this assumes the grouped query shape stays stable.

## `sources/perfetto/ui/src/plugins/org.kernel.SuspendResumeLatency/suspend_resume_details.ts`
- Purpose: detail panel for a selected suspend/resume slice, rendering extracted args plus a thread jump link.
- Important symbols: `SuspendResumeDetailsPanel`, `loadSuspendResumeEventDetails`, `goToThread`, `SuspendResumeEventDetails`.
- Dependencies: Mithril widgets (`DetailsShell`, `GridLayout`, `Tree`, `Timestamp`, `DurationWidget`, `Anchor`), trace `selection`, thread map, and trace-processor queries against `slice` and `thread_state`.
- Integration role: used as the `detailsPanel` factory in the latency track; it loads event metadata asynchronously then allows navigation to the covering `thread_state` row.
- Risks: the detail query filters `FROM slice WHERE slice_id = ${id}` while most code elsewhere uses `id`; this should be verified against schema. Missing thread-map entries render `null`, so some events may have no visible panel.

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/estimate_aggregator.ts`
- Purpose: area-selection aggregator showing Wattson subsystem estimate tracks as average power and total energy over the selected window.
- Important symbols: aggregator id `wattson_plugin_estimate_aggregation`, track-kind filters `CPUSS_ESTIMATE_TRACK_KIND` / `GPUSS_ESTIMATE_TRACK_KIND` / `TPUSS_ESTIMATE_TRACK_KIND`, `getEstimateTracksQuery`, and µW/mW unit toggle.
- Dependencies: generic aggregation interfaces, `RadioGroup`, selected track tags carrying `wattson`, and trace-processor module `wattson.estimates`.
- Integration role: builds a transient SQL view over `_wattson_base_components_avg_mw!` and exposes it through the shared aggregation UI.
- Risk/study note: query text is assembled by concatenating track tag names into SQL column references; correctness depends on those tags matching module output names exactly.

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/index.ts`
- Purpose: main Wattson plugin that detects supported subsystems, registers estimate/process/thread/package aggregators, creates subsystem estimate tracks, and optionally pins top power threads from route metrics.
- Important symbols/config: plugin id `org.kernel.Wattson`; static `windowsOfInterest`; detection helpers `hasWattson*Support`; `WINDOW_MAP`; `makeWattsonEstimateTrack`; `pinThreadPowerTracks`.
- Dependencies: `CounterTrack`, `SliceTrack`, aggregation-tab factory, Wattson-specific aggregators/utilities, track kinds, warning helpers, route args in `onActivate`, and multiple trace-processor Wattson modules.
- Integration role: orchestration layer for the Wattson feature set, spanning route-time activation, trace-time support probing, track registration, workspace grouping, and area-selection analytics.
- Risks: startup behavior depends on many module probes; partial support paths are complex. `windowsOfInterest` is static mutable state, so correct clearing is important across traces/sessions.

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/package_aggregator.ts`
- Purpose: shared base plus CPU/GPU-specific package-level Wattson aggregators for area selections.
- Important symbols: abstract `WattsonBasePackageSelectionAggregator`; concrete ids `wattson_plugin_package_aggregation` and `wattson_plugin_gpu_package_aggregation`; `doProbe`, `getQuery`, optional idle-cost column.
- Dependencies: generic aggregation interfaces, `CPU_SLICE_TRACK_KIND`, `RadioGroup`, and Wattson SQL modules such as `wattson.estimates` and `wattson.tasks.attribution`.
- Integration role: CPU variant summarizes precomputed `wattson_plugin_thread_summary`; GPU variant builds its own windowed attribution table and groups by `uid/package_name`.
- Risks: CPU path assumes `wattson_plugin_thread_summary` already exists from thread aggregation and does not recreate prerequisites. GPU path creates and drops shared temporary tables/views, so concurrent consumers could interfere.

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/process_aggregator.ts`
- Purpose: process-level Wattson aggregation for CPU area selections.
- Important symbols: id `wattson_plugin_process_aggregation`, CPU-track probe using `CPU_SLICE_TRACK_KIND`, and unit-scaling topbar.
- Dependencies: generic aggregation interfaces, `RadioGroup`, and precomputed `wattson_plugin_thread_summary`.
- Integration role: a second-level summarizer over thread aggregation output, grouping by `upid` into process rows with power/energy percentages.
- Risk/study note: like the CPU package aggregator, it assumes thread aggregation has already created prerequisite tables.

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/styles.scss`
- Purpose: minimal styling for Wattson warning UI.
- Important selectors: `.pf-wattson-warning` and `.pf-wattson-warning__list`; imports shared theme variables.
- Integration role: used by `createCpuWarnings` to render trace-config and idle-counter warnings with danger coloring.
- Risk/study note: very small surface; styling depends on class names emitted from warning helper code.

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/thread_aggregator.ts`
- Purpose: thread-level Wattson aggregation for CPU selections or Wattson per-thread tracks, with an action to materialize per-thread power tracks.
- Important symbols: id `wattson_plugin_thread_aggregation`, selected CPU/UTID probe logic, `addWattsonThreadTrack`, and generated prerequisite tables like `_wattson_ui_windowed_tasks` and `wattson_plugin_thread_summary`.
- Dependencies: generic aggregation interfaces, `CPU_SLICE_TRACK_KIND`, `WATTSON_THREAD_TRACK_KIND`, `Button`, `RadioGroup`, and trace-processor modules `wattson.aggregation`.
- Integration role: foundational aggregator that other CPU Wattson aggregators depend on, because it materializes thread summary tables reused later.
- Risks: SQL `WHERE` is built from selected CPU/UTID lists; empty selections are handled, but shared temporary object names mean repeated runs overwrite prior state by design.

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/track_kinds.ts`
- Purpose: central constants for Wattson-specific track tagging.
- Important symbols: `CPUSS_ESTIMATE_TRACK_KIND`, `GPUSS_ESTIMATE_TRACK_KIND`, `TPUSS_ESTIMATE_TRACK_KIND`, `WATTSON_THREAD_TRACK_KIND`.
- Integration role: shared contract between track registration code and selection aggregators/probes.
- Risk/study note: pure string constants; typos elsewhere will not be caught unless they import these names.

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/warning.ts`
- Purpose: inspects trace config metadata to report missing Wattson-related CPU tracing prerequisites and missing real `cpu_idle` counters.
- Important symbols: `FtraceEvent` enum, `missingWattsonCpuConfigs`, `createCpuWarnings`, and `linkify`.
- Dependencies: trace-processor `extract_metadata('trace_config_pbtxt')`, Wattson curve utility module, Mithril rendering, and shared anchor/linkification.
- Integration role: feeds descriptive warning content into CPU estimate track descriptions in the Wattson plugin.
- Risks: config detection uses regexes over pbtxt text, so formatting or equivalent config variants may be missed. The file lacks the standard copyright header present elsewhere.

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/wattson_thread_utils.ts`
- Purpose: utility to create and place a per-thread Wattson power counter track, optionally pinned and/or scrolled into view.
- Important symbols: `addWattsonThreadTrack`, generated URI `dev.perfetto.Sched#WattsonThreadCounter_${utid}`, `WATTSON_THREAD_TRACK_KIND`, and gap-filling SQL via `LEAD(...)`.
- Dependencies: `CounterTrack`, `Trace`, `TrackNode`, `THREAD_STATE_TRACK_KIND`, and Wattson task-attribution modules.
- Integration role: called from thread aggregation “Show” buttons and from plugin startup pinning logic to add focused power tracks into the workspace near the corresponding thread track.
- Risks: SQL interpolates `utid` directly; values are numeric/internal. Placement logic depends on finding an existing thread-state track by tag, otherwise it falls back to a generic name/location.

## `sources/perfetto/ui/src/protos/index.ts`
- Purpose: short alias exporting `protos.perfetto.protos` from generated protobuf JS output.
- Important symbols: default export from `../gen/protos`.
- Integration role: hides verbose generated namespace structure from consumers.
- Risk/study note: thin wrapper only; the comment has a typo (`actas`).

## `sources/perfetto/ui/src/public/analytics.ts`
- Purpose: public interface for analytics/event/error logging.
- Important symbols: `TraceCategories` union and `Analytics` methods `logEvent`, `logError`, `isEnabled`.
- Integration role: exposed through `App` so plugins/core code can report user actions and failures without binding to an implementation.
- Risk/study note: categories are a fixed string union, so taxonomy expansion requires API edits.

## `sources/perfetto/ui/src/public/app.ts`
- Purpose: pre-trace and app-wide public API surface available to plugins.
- Important symbols: `App` interface, manager properties (`commands`, `sidebar`, `omnibox`, `plugins`, `settings`, etc.), current `trace?`, navigation/open/close methods, `isInternalUser`.
- Integration role: root host interface; `Trace` later extends this with trace-scoped capabilities.
- Risk/study note: large surface area means interface churn affects many plugins.

## `sources/perfetto/ui/src/public/canvas_colors.ts`
- Purpose: semantic color contract used by track/overlay renderers.
- Important symbols: `CanvasColors` fields like `COLOR_BACKGROUND`, `COLOR_TEXT`, `COLOR_TIMELINE_OVERLAY`.
- Integration role: decouples renderer code from theme implementation details.
- Risk/study note: interface is theme-token only; no defaults or helpers are defined here.

## `sources/perfetto/ui/src/public/commands.ts`
- Purpose: public command system API.
- Important symbols: `Command`, `CommandManager`, command fields `id`, `name`, `callback`, `defaultHotkey`, `source`.
- Integration role: used by plugins to register palette/sidebar/shortcut actions and by the app to invoke them.
- Risk/study note: `callback` and `runCommand` are loosely typed with `unknown[]`, trading flexibility for type safety.

## `sources/perfetto/ui/src/public/details_panel.ts`
- Purpose: public contracts for generic details panels and track-event-specific detail panels, including optional permalink serialization.
- Important symbols: `DetailsPanel`, `TrackEventDetailsPanel`, `TrackEventDetailsPanelSerializeArgs`.
- Integration role: lets tracks expose event-specific UI while the core controls load scheduling, tab switching, and optional state serialization.
- Risk/study note: serialization state must be plain JS and mutable between construction and first `load()`, which is subtle but explicitly documented.

## `sources/perfetto/ui/src/public/exposed_commands.ts`
- Purpose: centralizes command IDs that frontend code references directly.
- Important symbols: `CRITICAL_PATH_CMD`, `CRITICAL_PATH_LITE_CMD`.
- Integration role: makes hard couplings to command ids explicit and searchable.
- Risk/study note: the file exists because plugin/core API is insufficient in some places; comments frame it as a smell.

## `sources/perfetto/ui/src/public/extra_sql_packages.ts`
- Purpose: interface definitions for externally injected SQL packages/modules.
- Important symbols: `SqlModule`, `SqlPackage`.
- Integration role: gives the UI a typed way to represent supplemental SQL content in special deployments.
- Risk/study note: purely structural; no loading/validation behavior here.

## `sources/perfetto/ui/src/public/feature_flag.ts`
- Purpose: public API for boolean feature flags and override state.
- Important symbols: `FeatureFlagManager`, `FlagSettings`, `Flag`, `OverrideState`.
- Integration role: lets core/plugins register flags and inspect/reset persisted overrides.
- Risk/study note: API is boolean-only; richer flag types would need a new surface.

## `sources/perfetto/ui/src/public/initial_page.ts`
- Purpose: trace-scoped API allowing plugins to suggest the first page shown after trace load.
- Important symbols: `InitialPageManager.suggest(route, priority)`.
- Integration role: separates app-scoped page registration from trace-scoped “landing page” choice.
- Risk/study note: priority ordering is numeric and convention-based; ties resolve by first registration.

## `sources/perfetto/ui/src/public/minimap.ts`
- Purpose: public contracts for minimap content providers.
- Important symbols: `MinimapCell`, `MinimapRow`, `MinimapContentProvider`, `MinimapManager`.
- Integration role: allows multiple providers to contribute summarized load data over a requested time span/resolution.
- Risk/study note: no caching or composition rules are defined here beyond provider priority.

## `sources/perfetto/ui/src/public/note.ts`
- Purpose: public API for point notes and span notes on the timeline.
- Important symbols: `NoteManager`, `AddNoteArgs`, `AddSpanNoteArgs`, `Note`, `SpanNote`.
- Integration role: lets plugins/core create annotated markers/ranges independent of selection or track data.
- Risk/study note: comments mention overriding by id and auto-assigned monotonic ids; typo `previosly` indicates comment-only rough edges.

## `sources/perfetto/ui/src/public/omnibox.ts`
- Purpose: public API for omnibox prompts and custom omnibox modes.
- Important symbols: `OmniboxModeDescriptor`, overloaded `OmniboxManager.prompt`, `registerMode`, `activateRegisteredMode`, `PromptChoices<T>`.
- Integration role: supports both transient user prompts and richer plugin-defined command/search modes.
- Risk/study note: overload-heavy API is flexible but easy to misuse without careful typing.

## `sources/perfetto/ui/src/public/page.ts`
- Purpose: page registration contract for route-based pages.
- Important symbols: `PageManager.registerPage`, `PageHandler.route`, `PageHandler.render`, optional `pluginId`.
- Integration role: lets plugins add application pages while keeping rendering Mithril-based.
- Risk/study note: comments/documentation still mention older examples and minor wording issues (`response` instead of `respond`).

## `sources/perfetto/ui/src/public/plugin.ts`
- Purpose: core plugin API, split into constructor/static side and trace-scoped instance side.
- Important symbols: `PerfettoPluginStatic<T>`, `PerfettoPlugin`, `PluginManager`.
- Integration role: defines plugin ids, dependencies, optional `onActivate`, trace-time instantiation contract, and lookup of enabled plugins.
- Risk/study note: constructor signature is part of the public contract, so plugin class shape changes are sensitive.

## `sources/perfetto/ui/src/public/raf.ts`
- Purpose: abstraction for scheduling full/canvas redraws and subscribing to canvas redraw events.
- Important symbols: `Raf.scheduleFullRedraw`, `scheduleCanvasRedraw`, `addCanvasRedrawCallback`.
- Integration role: decouples rendering triggers from direct `requestAnimationFrame` use.
- Risk/study note: minimal API; lifetime/disposal responsibilities are left to consumers.

## `sources/perfetto/ui/src/public/route_schema.ts`
- Purpose: zod schema for parsing route/query arguments into typed `RouteArgs`.
- Important symbols/config: `ROUTE_SCHEMA`, `argSchema`, permissive `.catchall(argSchema)`, typed fields like `url`, `enablePlugins`, `startupCommands`, `rpc_port`.
- Integration role: core router validation layer; also permits plugin-specific passthrough args.
- Risks: all known fields use `.catch(undefined)`, intentionally tolerating bad values but potentially hiding malformed inputs. Everything beyond strings/booleans is stringly typed at this layer.

## `sources/perfetto/ui/src/public/scroll_helper.ts`
- Purpose: typed arguments for scrolling/panning helpers.
- Important symbols: `ScrollToArgs`, `time.behavior`, `track.expandGroup`.
- Integration role: shared contract between selection/navigation code and actual scrolling implementation.
- Risk/study note: interface only; comments are the main source of behavioral guarantees.

## `sources/perfetto/ui/src/public/search.ts`
- Purpose: public search-provider API for plugin/extensible event search.
- Important symbols: `SearchSource`, `SearchResult`, `FilterExpression`, `SearchProvider`, `SearchManager`.
- Integration role: providers choose relevant tracks and return SQL filter/join fragments that the core can compile into search queries.
- Risks: SQL clauses are string-based, so correctness and safety are delegated to provider implementations. `FilterExpression.columns` is flexible but easy to misuse.

## `sources/perfetto/ui/src/public/selection.ts`
- Purpose: central public model for all selection types plus the selection manager and area-selection tabs.
- Important symbols: `Selection`, `TrackEventSelection`, `TrackSelection`, `AreaSelection`, `SelectionManager`, `areaSelectionsEqual`.
- Integration role: connects timeline selection, scrolling, SQL-event resolution, aggregation tabs, and selection-aware plugins.
- Risks: `areaSelectionsEqual` only compares `start`, `end`, and `trackUris`, not resolved `tracks`; callers must understand that equivalence definition.

## `sources/perfetto/ui/src/public/settings.ts`
- Purpose: public API for typed settings registration, storage, reset, and custom rendering.
- Important symbols: `SettingDescriptor<T>`, `Setting<T>`, `SettingsManager`, `SettingRenderer<T>`.
- Integration role: gives core/plugins a typed configuration surface with Zod validation and optional custom UI.
- Risk/study note: comments document `.meta({secret: true})` conventions for future export/redaction, but enforcement is outside this file.

## `sources/perfetto/ui/src/public/side_panel.ts`
- Purpose: experimental API for a global right-side panel with plugin-registered tabs.
- Important symbols: `SidePanelTabDescriptor`, `SidePanelManager.registerTab`, `showTab`.
- Integration role: trace/app code can add persistent auxiliary UI without reusing the main tab system.
- Risk/study note: explicitly marked experimental; plugin consumers should expect breakage.

## `sources/perfetto/ui/src/public/sidebar.ts`
- Purpose: public API and fixed-section schema for the left sidebar.
- Important symbols: `SIDEBAR_SECTIONS`, `SidebarManager`, discriminated `SidebarMenuItem` union.
- Integration role: lets commands, actions, and links be surfaced in structured sidebar sections with dynamic labels/disabled states.
- Risk/study note: several menu-item properties are per-render callbacks, so heavy computations there would affect UI performance.

## `sources/perfetto/ui/src/public/statusbar.ts`
- Purpose: public status-bar item registration API.
- Important symbols: `StatusbarItem.renderItem`, optional `popupContent`, `StatusbarManager.registerItem`.
- Integration role: lightweight extension point for compact status indicators and popups.
- Risk/study note: item rendering is callback-based and must stay cheap.

## `sources/perfetto/ui/src/public/stream.ts`
- Purpose: chunked trace ingestion interface.
- Important symbols: `TraceChunk` and `TraceStream.readChunk()`.
- Integration role: lets traces be opened progressively from arbitrary sources rather than only from files/URLs.
- Risk/study note: no backpressure/cancelation surface is defined here.

## `sources/perfetto/ui/src/public/tab.ts`
- Purpose: public tab system contracts.
- Important symbols: `TabManager`, `Tab`, `TabDescriptor`, `addDefaultTab`, `isEphemeral`.
- Integration role: plugins register side-by-side content panes with URIs and titles.
- Risk/study note: tab URIs are the stable addressing key; collisions would be problematic.

## `sources/perfetto/ui/src/public/task_tracker.ts`
- Purpose: observability interface for in-flight async work.
- Important symbols: `TaskInfo`, `TaskTracker.track`, `size`, `idle`, `tasks`.
- Integration role: makes background work visible for diagnostics and idle detection without owning scheduling itself.
- Risk/study note: tasks are opt-in; untracked async work remains invisible.

## `sources/perfetto/ui/src/public/timeline.ts`
- Purpose: public contract for viewport navigation, timestamp formatting, hover/highlight state, and timezone settings.
- Important symbols: `Timeline`, `TimestampFormat`, `DurationPrecision`, pan/zoom/panIntoView APIs, `visibleWindow`, hover/highlight fields.
- Integration role: primary imperative API for trace navigation and global timeline presentation.
- Risk/study note: this interface is broad and mixes navigation, hover state, and formatting state; consumers need discipline to avoid overcoupling.

## `sources/perfetto/ui/src/public/trace.ts`
- Purpose: full trace-scoped public API, extending `App` with engine, timeline, tracks, selection, workspace, status bar, minimap, search, and trace file access.
- Important symbols: `Trace`, `TraceAttrs`, `scrollTo`, `mountStore`, `getTraceFile`, `loadingErrors`, `trash`, `onTraceReady`.
- Integration role: main entry point passed into `onTraceLoad()` and widely injected through the UI.
- Risk/study note: very large interface; plugin compatibility depends on this surface remaining coherent.

## `sources/perfetto/ui/src/public/trace_info.ts`
- Purpose: immutable metadata contract describing the loaded trace/session.
- Important symbols: `traceTitle`, `traceUrl`, `start/end`, `unixOffset`, `tzOffMin`, `traceTypes`, `hasFtrace`, `uuid`, `cached`, `downloadable`.
- Integration role: summary data for display, feature gating, and trace-file behaviors.
- Risk/study note: comments distinguish import errors from UI-side loading errors; callers may need both.

## `sources/perfetto/ui/src/public/track.ts`
- Purpose: main public track/rendering API, covering registration, renderer lifecycle, event details, settings, overlays, and tagging.
- Important symbols: `TrackManager`, `Track`, `TrackRenderer`, `TrackTags`, `TrackRenderContext`, `TrackMouseEvent`, `Overlay`, `TrackSetting`.
- Integration role: foundational contract for all timeline tracks and cross-track systems such as selection, flows, filtering, and overlays.
- Risks: very broad API with many optional hooks. `TrackTags` is partly structured and partly open-ended, which is flexible but weakly typed. Several legacy comments indicate ongoing refactoring.

## `sources/perfetto/ui/src/public/track_kinds.ts`
- Purpose: shared core-recognized track-kind constants.
- Important symbols: `CPU_SLICE_TRACK_KIND`, `THREAD_STATE_TRACK_KIND`, `SLICE_TRACK_KIND`, `COUNTER_TRACK_KIND`, `ANDROID_LOGS_TRACK_KIND`.
- Integration role: legacy tagging vocabulary used by selection aggregators and plugins.
- Risk/study note: comments explicitly call this a legacy/circular-import avoidance file.

## `sources/perfetto/ui/src/public/utils.ts`
- Purpose: helper utilities for track naming, common track URIs, and time-span selection fallback.
- Important symbols: `getTrackName`, `getThreadOrProcUri`, `getThreadUriPrefix`, `getTimeSpanOfSelectionOrVisibleWindow`, `maybeMachineLabel`.
- Integration role: common naming and navigation logic shared across plugins/core track builders.
- Risks: `getTrackName` encodes a fairly large precedence tree; changes can subtly alter UI naming across many track types. `getThreadOrProcUri` throws if both ids are absent.

## `sources/perfetto/ui/src/public/workspace.ts`
- Purpose: in-memory workspace/tree model for track layout, grouping, indexing, pinning, and cloning.
- Important symbols: `WorkspaceManager`, `TrackNode`, `Workspace`, session-unique id generation, child insertion/removal/index propagation methods.
- Integration role: underpins the visible track hierarchy and pinned-track area; many plugins build `TrackNode` trees against this API.
- Risks: mutable tree/index bookkeeping is intricate. `Workspace.getTrackByUri` uses a linear search over `tracks.flatTracks` rather than the URI map used inside `TrackNode`, which may matter at scale. Comments contain a few direction/name mismatches (`addChildLast`/`start`, `addChildFirst`/`end`).

## `sources/perfetto/ui/src/public/workspace_unittest.ts`
- Purpose: unit tests for workspace/track-tree indexing, ordering, visibility ancestry, flattening, and cloning.
- Important coverage: index propagation when adding/removing nested groups before/after workspace attachment; `findClosestVisibleAncestor`; `addChildInOrder`; `flatTracksOrdered`; shallow vs deep `clone`.
- Integration role: regression net for the mutable workspace tree implementation.
- Risk/study note: test names include a duplicate `getNodeByKey`; coverage is good for indexing/order behavior but does not exercise pinned-track behavior.

## `sources/perfetto/ui/src/service_worker/service_worker.ts`
- Purpose: service worker implementing offline caching, versioned asset installation, same-origin/external-request firewalling, and special `/_open_trace/...` upload-to-open flow.
- Important symbols/config: `CACHE_NAME`, `OPEN_TRACE_PREFIX`, `INDEX_TIMEOUT_MS`, `INSTALL_TIMEOUT_MS`, `ALLOWLISTED_DOMAINS`, `checkFirewall`, `handleHttpRequest`, `handleOpenTraceRequest`, `installAppVersionIntoCache`, `fetchWithTimeout`.
- Dependencies: Service Worker APIs (`caches`, `clients`, fetch events, `Request`, `Response`, `FormData`), manifest JSON at `${version}/manifest.json`.
- Integration role: production infrastructure code for offline UI availability and safe loading of traces posted into the app.
- Risks: firewall policy is restrictive and rule-based; legitimate external requests can be blocked if not allowlisted. `postedFiles` is in-memory only, so the POST-to-GET handoff relies on the worker surviving long enough. Cache/version logic is complex and critical.

## `sources/perfetto/ui/src/service_worker/tsconfig.json`
- Purpose: TypeScript config for compiling the service worker separately from main UI code.
- Important config: extends `../../tsconfig.base.json`, outputs to `../../out/tsc/service_worker`, uses libs `webworker` and `es2020`, excludes `../gen/`, and clears `types`.
- Integration role: ensures service-worker code is built with the correct global typings and output location.
- Risk/study note: empty `types` prevents ambient Node/test typings from leaking into the worker build.

## `sources/perfetto/ui/src/test/aggregation.test.ts`
- Purpose: serial Playwright coverage of aggregation UI for sched, GPU counters, frame timeline, and slices.
- Important flows: area selections by mouse drag; switching aggregation tabs (`CPU by process`); sorting via column-header controls; screenshots of drawer panel states.
- Dependencies: `PerfettoTestHelper`, Playwright `Page`/`Locator`, trace fixture `api34_startup_cold.perfetto-trace`.
- Integration role: end-to-end regression coverage for aggregation rendering and interaction.
- Risk/study note: screenshot- and coordinate-driven tests are sensitive to layout changes and timing.

## `sources/perfetto/ui/src/test/arcvm_trace.test.ts`
- Purpose: serial screenshot tests for machine-labeled sched and ftrace tracks on an ARCVM trace.
- Important flows: load `arcvm_trace.pb.gz`, capture default timeline, expand `Ftrace Events`, capture again.
- Integration role: verifies cross-machine labeling behavior in the UI.
- Risk/study note: coverage is visual only; assertions are implicit in screenshot diffs.

## `sources/perfetto/ui/src/test/canvas_renderer.test.ts`
- Purpose: validates Canvas 2D fallback rendering when WebGL is disabled via feature flags.
- Important setup: visit `/?testing=1`, write `perfettoFeatureFlags` with `webglRendering: 'OVERRIDE_FALSE'`, then open `synth_1.pb`.
- Integration role: E2E guard for non-WebGL environments and feature-flag handling.
- Risk/study note: depends on localStorage flag schema staying stable.

## `sources/perfetto/ui/src/test/chrome_rendering_desktop.test.ts`
- Purpose: serial screenshot tests for a desktop Chrome rendering trace, including track expansion and slice-flow visualization.
- Important flows: open `chrome_rendering_desktop.pftrace`, expand `Browser 12685`, search/select `GenerateRenderPass`, trigger flow visualization with `f`.
- Integration role: regression coverage for Chrome rendering UI paths and flow overlays.
- Risk/study note: relies on helper search behavior and specific track naming.

## `sources/perfetto/ui/src/test/chrome_scroll_jank_plugin.test.ts`
- Purpose: plugin-specific E2E tests for Chrome Scroll Jank tracks and details-panel navigation links.
- Important symbols: imported `EVENT_LATENCY_TRACK`, `SCROLL_TIMELINE_TRACK`, `SCROLL_TIMELINE_V4_TRACK`; helper `selectPluginSlice()` queries plugin tables directly then uses `trace.selection.selectTrackEvent`.
- Dependencies: enabled plugin `org.chromium.ChromeScrollJank`, trace fixture `chrome/scroll_m144.pftrace`, Playwright, in-page access to `self.app.trace`.
- Integration role: validates plugin-generated slices plus cross-entity navigation paths that omnibox search cannot reach.
- Risks: helper builds raw SQL with interpolated names/timestamps inside `page.evaluate`; test stability depends on exact fixture contents and plugin table schema.

## `sources/perfetto/ui/src/test/debug_tracks.test.ts`
- Purpose: serial tests for creating, interacting with, pivoting, and removing debug tracks from a SQL query result.
- Important flows: switch omnibox to SQL mode with `:`, run `SQL_QUERY`, click `Add debug track`, name the track, optionally set a pivot column, click a debug slice, close the track.
- Integration role: E2E coverage of SQL-query-to-track workflow and debug-track UI affordances.
- Risk/study note: uses fixed mouse coordinates and DOM text labels; likely brittle across UI layout changes.

## `sources/perfetto/ui/src/test/ftrace_tracks_and_tab.test.ts`
- Purpose: serial screenshot tests for ftrace track-group expansion and the ftrace drawer tab.
- Important flows: open `api34_startup_cold.perfetto-trace`, toggle `Ftrace Events`, open “More Tabs”, choose `Ftrace Events`.
- Integration role: verifies both timeline and tab-based entry points for ftrace data.
- Risk/study note: mostly smoke coverage with visual assertions.

## `sources/perfetto/ui/src/test/funcgraph_trace.test.ts`
- Purpose: serial screenshot tests for CPU and thread funcgraph tracks on a large trace.
- Important flows: marked `test.slow()`, opens `ui-funcgraph.pftrace`, expands CPU/Funcgraph and a thread group, captures screenshots.
- Integration role: regression guard for funcgraph-specific track generation and rendering.
- Risk/study note: large trace and deep tree navigation make timing more fragile.

## `sources/perfetto/ui/src/test/glinfo.test.ts`
- Purpose: diagnostic Playwright test that logs WebGL capability information rather than asserting behavior.
- Important symbols: in-page collection of WebGL1/WebGL2 support, renderer/vendor/version/capability limits, shader precision, supported extensions.
- Integration role: quick environment introspection for rendering/test infrastructure issues.
- Risk/study note: not a true pass/fail functional test beyond “can execute JS and log info”; its value is operational debugging.
