## `sources/perfetto/ui/src/frontend/idle_detector.ts`
- Purpose: test-facing quiescence detector exposed as `window.waitForPerfettoIdle()`, polling via `requestIdleCallback` until frontend/network/render/animation activity stops.
- Key symbols: `IdleDetector`, `IDLE_HYSTERESIS_MS`, `TIMEOUT_MS`, `idleIndicators()`; indicators include trace loading, engine pending requests, RAF redraws, app/frontend task trackers, running finite animations, progress bar DOM, and omnibox message mode DOM.
- Dependencies/integration: reads `AppImpl.instance`, `raf.hasPendingRedraws`, legacy frontend `taskTracker`, and DOM animation/query selectors; wired from `frontend/index.ts`.
- Risks/study notes: `deadline` and deferred `promise` are created at instance construction, not per `waitForPerfettoIdle()` call, so reusing an instance would carry stale timeout/promise state; success depends on UI CSS class conventions and `requestIdleCallback` availability.

## `sources/perfetto/ui/src/frontend/idle_detector_interface.ts`
- Purpose: narrow typing for the global test hook on `window`.
- Key symbols: `IdleDetectorWindow.waitForPerfettoIdle(minIdleMs?) => Promise<void>`.
- Dependencies/integration: consumed by `frontend/index.ts` when attaching the detector to `window`.
- Risks/study notes: interface only types the global contract; no runtime guard or namespace isolation.

## `sources/perfetto/ui/src/frontend/index.ts`
- Purpose: main Perfetto UI bootstrapper covering CSP setup, settings registration, app initialization, CSS/font loading, Mithril mount, plugin activation, RPC detection, service worker install, and test idle hook wiring.
- Key symbols/config: `CSP_WS_PERMISSIVE_PORT` feature flag, `setupContentSecurityPolicy()`, `main()`, `onCssLoaded()`, `onWindowLoaded()`, `maybeChangeRpcPortFromFragment()`, theme/startup-command/settings registrations, `ThemeProvider`, `UiMain`, plugin lists `CORE_PLUGINS`/`NON_CORE_PLUGINS`.
- Dependencies/integration: central coordinator for `AppImpl`, router, analytics, Mithril/RAF mount, RPC engine, service worker, modal/dialogs, hotkeys, settings, assets, and trace URL/postMessage flows.
- Risks/study notes: CSP and RPC behavior are route/flag dependent; startup commands and theme force remounts through keying; route-triggered trace opening is intentionally delayed until HTTP RPC probe completes to avoid clobbering existing TP state.

## `sources/perfetto/ui/src/frontend/omnibox.ts`
- Purpose: full omnibox UI/behavior layer for command mode, prompt mode, search mode, and registered custom modes.
- Key symbols: `Omnibox`, `OmniboxWidget`, `OmniboxOptionRow`, `fuzzyFilterCommands()`, `renderCommandOmnibox()`, `renderSearchOmnibox()`, recent-command heuristic with `RECENT_COMMANDS_LIMIT`, keyboard navigation/submit/close behavior.
- Dependencies/integration: heavily coupled to `AppImpl.instance.omnibox`, command registry, trace search manager, Mithril widgets (`Popup`, `Button`, `Chip`, `Tooltip`-style components), and topbar SCSS classes.
- Risks/study notes: outside-click listeners are manually managed and force redraws through `raf`; search only triggers at `value.length >= 4`; recent command history is session-local and unsaved; highlighted option scroll is DOM-driven.

## `sources/perfetto/ui/src/frontend/permalink.ts`
- Purpose: serializes shareable UI state plus optional trace URL, uploads trace/state to GCS, and restores permalinks including limited legacy format recovery.
- Key symbols: `PERMALINK_SCHEMA`, `uploadTraceBlob()`, `createPermalink()`, `loadPermalink()`, `tryLoadLegacyPermalink()`, `updateStatus()`.
- Dependencies/integration: uses state serialization/parsing, `GcsUploader`, `AppImpl.instance.openTraceFromUrl`, analytics, and modal error reporting.
- Risks/study notes: only `FILE`, `ARRAY_BUFFER`, and `URL` trace sources are supported for sharing; app-state parsing failure still attempts to open the trace; legacy conversion preserves only minimal viewport/pinned-track data.

## `sources/perfetto/ui/src/frontend/post_message_handler.ts`
- Purpose: handles cross-window/iframe messaging for opening traces, scrolling to ranges, PING/PONG readiness, help toggling, and CSS constant reload.
- Key symbols: `isTrustedOrigin()`, `postMessageHandler()`, `sanitizePostedTrace()`, `scrollToTimeRange()`, origin persistence in `trustedOrigins`, `PostedTrace`/`PostedScrollToRange`.
- Dependencies/integration: uses `AppImpl` trace-opening APIs, modal confirmation, app-state GCS loading/parsing, CSS/help modules, and `window.postMessage` plumbing.
- Risks/study notes: trust logic mixes hardcoded corp domains, localhost, same-origin, and user-saved origins; `sanitizeString` is permissive but lossy; event listener may be removed after first trace unless `keepApiOpen`; repeated polling for scroll-to-range is bounded but timer-based.

## `sources/perfetto/ui/src/frontend/post_message_handler_unittest.ts`
- Purpose: unit coverage for origin trust classification.
- Key symbols: tests for baked-in trusted origins, `localStorage`-based trusted origins, corp/googler/proxy host patterns, localhost/IPv6 cases.
- Dependencies/integration: exercises only `isTrustedOrigin()`.
- Risks/study notes: no test coverage for full `postMessageHandler()` control flow, trace sanitization, modal prompting, or `PING`/`PONG`.

## `sources/perfetto/ui/src/frontend/rpc_http_dialog.ts`
- Purpose: probes external `trace_processor --httpd`, then drives user choice between matched UI, mismatched RPC, builtin WASM, or preloaded-trace reuse.
- Key symbols/config: `CURRENT_API_VERSION`, `checkHttpRpcConnection()`, dialog enums/results, `isVersionAvailable()`, `navigateToVersion()`, message builders for prompt/incompatibility/version mismatch.
- Dependencies/integration: `HttpRpcEngine.checkConnection()`, `AppImpl.instance.httpRpc`, generated `VERSION`, protobuf `StatusResult`, and modal UI.
- Risks/study notes: version probing uses a 1s fetch timeout and silent undefined fallback; control flow mutates global engine mode and may redirect whole page; compatibility checks are split between version code and RPC API version.

## `sources/perfetto/ui/src/frontend/service_worker_controller.ts`
- Purpose: main-thread controller for service worker registration, bypassing, lifecycle observation, and UI redraw hooks.
- Key symbols: `BypassCache`, `ServiceWorkerController.install()`, `setBypass()`, `monitorWorker()`, `BYPASS_ID`.
- Dependencies/integration: browser `caches`, `navigator.serviceWorker`, serving-root/version-dir helpers, `raf.scheduleFullRedraw()`, `reportError()`.
- Risks/study notes: localhost defaults to bypass unless user re-enables via `localStorage`; only root-path deployments register SW; bypass state is shared via Cache Storage instead of localStorage/IndexedDB to communicate with the worker.

## `sources/perfetto/ui/src/frontend/side_panel.scss`
- Purpose: styling for the right-side split panel/tab container.
- Key symbols/config: `.pf-side-panel`, `.pf-side-panel__tabs`, `.pf-tabs__content { overflow: auto; }`.
- Dependencies/integration: expects `Tabs` widget DOM structure and CSS variables from the theme.
- Risks/study notes: minimal rules; scroll behavior depends on nested tab content sizing.

## `sources/perfetto/ui/src/frontend/side_panel.ts`
- Purpose: wraps page content with an optional resizable side panel showing registered tabs.
- Key symbols/config: `SidePanelContainer()`, `DEFAULT_WIDTH_PX = 400`, `MIN_WIDTH_PX = 200`, `SplitPanel`, `Tabs`.
- Dependencies/integration: reads `SidePanelManagerImpl.registeredTabs/currentTabUri/visible`, emits `showTab()` on tab changes, stores width in component closure.
- Risks/study notes: width is ephemeral UI state, not persisted; hidden when no tabs or manager invisible; uses `controlledPanel: 'second'` so resize semantics are delegated to `SplitPanel`.

## `sources/perfetto/ui/src/frontend/statusbar.scss`
- Purpose: bottom status bar styling.
- Key symbols/config: `.pf-statusbar` grid area, baseline-aligned flex layout, sidebar-themed colors, top border.
- Dependencies/integration: matches `renderStatusBar()` output and button styling.
- Risks/study notes: styles all direct child `.pf-button` elements to remove border radius.

## `sources/perfetto/ui/src/frontend/statusbar.ts`
- Purpose: renders persistent bottom status bar with optional task tracker and trace-supplied status items.
- Key symbols: `SHOW_TASK_TRACKER_FLAG`, `renderStatusBar(app)`, popup wrapping for items with `popupContent`.
- Dependencies/integration: consumes `app.trace?.statusbar.statusBarItems`, `TaskStatus`, `Button`, `Popup`.
- Risks/study notes: item rendering is trace-defined, so shape/behavior is externally extensible; task tracker visibility is feature-flagged.

## `sources/perfetto/ui/src/frontend/task_status.scss`
- Purpose: styling for the status-bar task activity indicator and popup list.
- Key symbols/config: `.pf-task-status`, `__count`, `__list`, `__item`, `__elapsed`; compact font and tabular numerics.
- Dependencies/integration: used by `TaskStatus` plus theme variables.
- Risks/study notes: fixed width `42px` constrains large task counts.

## `sources/perfetto/ui/src/frontend/task_status.ts`
- Purpose: small status indicator that shows current app task count and a tooltip listing task labels/elapsed times.
- Key symbols: `formatElapsed()`, `TaskStatus`, `TaskStatusAttrs.app`.
- Dependencies/integration: consumes `app.taskTracker` from public API and renders `Tooltip`, `Icon`, `PopupPosition.Top`.
- Risks/study notes: tooltip only appears when `count > 0`; elapsed values are snapshots from tracker, so refresh cadence depends on outer redraws.

## `sources/perfetto/ui/src/frontend/task_tracker.ts`
- Purpose: older frontend-local promise tracker used for progress messages and idle detection.
- Key symbols: `TaskTracker.trackPromise()`, `hasPendingTasks()`, `progressMessage()`, singleton export `taskTracker`.
- Dependencies/integration: used by `idle_detector.ts` and `trace_url_handler.ts` for legacy pending-task visibility.
- Risks/study notes: timing uses `new Date().getMilliseconds()`, which wraps every second and makes elapsed math incorrect across second boundaries; only first pending promise contributes to `progressMessage()`; this coexists with a newer tracker implementation, so there are two task-tracking systems.

## `sources/perfetto/ui/src/frontend/task_tracker/task_tracker.ts`
- Purpose: newer generic task observability implementation backing the public task tracker API.
- Key symbols: `TaskTrackerImpl.track()`, `size`, `idle`, `hasPendingTasks()`, `tasks`; internal `pending: Set<TaskEntry>`.
- Dependencies/integration: implements `public/task_tracker` interfaces, uses `performance.now()`, and is surfaced in UI via `TaskStatus` and idle detection through `AppImpl.instance.taskTracker`.
- Risks/study notes: tracker is opt-in only; callers must wrap promises themselves; `.finally().catch(() => {})` avoids unhandled rejection on the tracking side while preserving original promise behavior.

## `sources/perfetto/ui/src/frontend/task_tracker/task_tracker_unittest.ts`
- Purpose: tests the newer `TaskTrackerImpl`.
- Key symbols: verifies idle/size/tasks defaults, passthrough return value, resolve/reject cleanup, default label, multi-promise tracking.
- Dependencies/integration: uses `defer()` helper and microtask waits to observe `.finally()` cleanup.
- Risks/study notes: tests cover core lifecycle well but not UI integration or redraw timing.

## `sources/perfetto/ui/src/frontend/task_tracker_unittest.ts`
- Purpose: tests the legacy frontend `TaskTracker`.
- Key symbols: checks empty state, pending detection, and `progressMessage()` format.
- Dependencies/integration: only exercises old tracker API.
- Risks/study notes: does not expose the `Date.getMilliseconds()` elapsed bug because it only checks `0s` immediately after start.

## `sources/perfetto/ui/src/frontend/theme_provider.scss`
- Purpose: defines root theme CSS variables for light/dark modes and app-wide inherited colors/background/scrollbar styling.
- Key symbols/config: `.pf-theme-provider--light`, `.pf-theme-provider--dark`, numerous `--pf-*` palette tokens, sidebar-specific tokens, chart palette tokens, optional `--pf-img-filter`.
- Dependencies/integration: consumed by virtually all frontend SCSS via CSS variables; mounted by `ThemeProvider`.
- Risks/study notes: `display: contents` means no box generation; theme switching relies on remount/key changes from `index.ts`.

## `sources/perfetto/ui/src/frontend/theme_provider.ts`
- Purpose: lightweight Mithril wrapper that applies the theme class around children.
- Key symbols: `ThemeProviderAttrs.theme`, `ThemeProvider.view()`.
- Dependencies/integration: used as the top-level visual theme boundary in `index.ts`.
- Risks/study notes: no state of its own; correctness depends entirely on SCSS variable definitions matching the `dark|light` string union.

## `sources/perfetto/ui/src/frontend/topbar.scss`
- Purpose: styles the topbar and omnibox, including command/prompt/message/query variants and dropdown.
- Key symbols/config: `.pf-topbar`, `.pf-omnibox`, variant modifiers like `--command-mode`, `--message-mode`, dropdown row highlighting, stepthrough controls.
- Dependencies/integration: tightly coupled to `Topbar`/`Omnibox` markup and theme mixins/variables.
- Risks/study notes: idle detection explicitly checks `.pf-omnibox--message-mode`; highlighted dropdown rows recolor chips for contrast.

## `sources/perfetto/ui/src/frontend/topbar.ts`
- Purpose: renders topbar with omnibox, trace error icon/popup, and side-panel toggle.
- Key symbols: `TraceErrorIcon`, `renderSidePanelToggle()`, `Topbar`.
- Dependencies/integration: reads `AppImpl.instance.omnibox`, trace import/loading error counts, `Router.navigate('#!/info')`, `sidePanel` manager state.
- Risks/study notes: trace error popup auto-opens once until dismissed; side-panel toggle mutates manager visibility/current tab directly; topbar layout reacts to main sidebar visibility via CSS class.

## `sources/perfetto/ui/src/frontend/trace_actions.ts`
- Purpose: user-facing trace actions for conversion, download, and metatracing lifecycle.
- Key symbols: `convertTraceToSystrace()`, `convertTraceToJson()`, `downloadTrace()`, `toggleMetatrace()`, `recordMetatrace()`, `finaliseMetatrace()`.
- Dependencies/integration: analytics, trace-source discrimination, download helpers, conversion worker APIs, metatracing core APIs, modal confirmation for low-precision WASM timers.
- Risks/study notes: download/share support is intentionally source-type dependent; metatrace precision warning hinges on `crossOriginIsolated` or HTTP RPC engine mode.

## `sources/perfetto/ui/src/frontend/trace_converter.ts`
- Purpose: worker bridge for heavy trace conversions/downloads/open-in-legacy flows.
- Key symbols: message union `Args`, `makeWorkerAndPost()`, `convertTraceToJsonAndDownload()`, `convertTraceToSystraceAndDownload()`, `convertToJson()`, `convertTraceToPprofAndDownload()`.
- Dependencies/integration: loads `traceconv_bundle.js`, updates omnibox status, downloads converted buffers, decodes legacy JSON, and surfaces worker errors through existing error dialog logic.
- Risks/study notes: worker lifetime is not explicitly terminated here; status/error handling is message-protocol driven and assumes the worker emits `jobCompleted`.

## `sources/perfetto/ui/src/frontend/trace_share_utils.ts`
- Purpose: decides whether/how a trace can be shared, generating full permalinks or placeholder-substituted state-only links.
- Key symbols: `isShareable()`, `STATE_HASH_PLACEHOLDER`, `shareTrace()`.
- Dependencies/integration: uses `permalink.ts`, `AppImpl.instance.isInternalUser`, modal/copyable-link UI, and trace source URL semantics.
- Risks/study notes: sharing policy is intentionally stricter for externally opened traces; placeholder-based state injection is string replacement on the original URL.

## `sources/perfetto/ui/src/frontend/trace_url_handler.ts`
- Purpose: route-argument dispatcher for permalinks, direct trace URLs, Android Bug Tool, legacy record URLs, and local cache keys.
- Key symbols: `maybeOpenTraceFromRoute()`, `maybeOpenCachedTrace()`, `loadTraceFromUrl()`, `openTraceFromAndroidBugTool()`.
- Dependencies/integration: router, cache manager, `permalink.ts`, ABT loader, legacy frontend `taskTracker`, `AppImpl` trace-opening APIs, modal prompts.
- Risks/study notes: cached-trace logic is explicitly idempotent and history-aware; localhost URL traces are eagerly fetched to a `File` to avoid later share/re-fetch failures; still uses the older task tracker, not the newer public tracker.

## `sources/perfetto/ui/src/frontend/ui_main.scss`
- Purpose: grid layout shell for sidebar, topbar, loading bar, alerts, page content, and status bar.
- Key symbols/config: `.pf-ui-main` grid template areas/rows/columns, `__loading`, `__page-container`.
- Dependencies/integration: matches `UiMain` child order and CSS variable theming.
- Risks/study notes: `overflow: hidden` at root and `overflow: auto` on page container mean scroll ownership is centralized.

## `sources/perfetto/ui/src/frontend/ui_main.ts`
- Purpose: top-level mounted UI component for a trace/session, responsible for page title, layout assembly, loading indicator, modal layer, cookie consent, side panel, and optional status bar.
- Key symbols: `showStatusBarFlag`, `APP_TITLE`, `UiMain.view()`, `isSomethingLoading`.
- Dependencies/integration: pulls from `AppImpl.instance`, main sidebar/topbar/side panel/status bar components, legacy frontend `taskTracker`, and CSS constant initialization.
- Risks/study notes: the loading bar merges three signals: trace load, engine pending SQL, and legacy frontend tasks; because `UiMain` is remounted on trace/theme change, constructor side effects like `document.title` are per-trace.

## `sources/perfetto/ui/src/frontend/value.ts`
- Purpose: defines a small JSON-like view model and renderer for tree-based value inspection with optional buttons/context menus.
- Key symbols: `value()`, `maybeValue()`, `dict()`, `array()`, `renderDict()`, type guards `isArray/isDict/isStringValue`.
- Dependencies/integration: built on `Tree`/`TreeNode`, `PopupMenu`, and `Button`; likely reused by details panels or inspectors.
- Risks/study notes: keys are iterated with `Object.keys`, so property order is JS insertion order; arrays/dicts filter `null` but not `undefined`; file header contains a license-comment typo (`you may not use size file`).

## `sources/perfetto/ui/src/frontend/views/engine_status_badge.ts`
- Purpose: sidebar footer badge summarizing engine mode and pending-query/failure state.
- Key symbols: `EngineStatusBadge`, `resolveMode()`.
- Dependencies/integration: reads current trace engine plus `app.httpRpc` fallback state; uses sidebar badge CSS classes.
- Risks/study notes: label `"WSM"` looks like a typo for `"WASM"`; pre-engine mode inference is intentionally approximate until actual engine creation.

## `sources/perfetto/ui/src/frontend/views/hiring_banner.ts`
- Purpose: optional sidebar ribbon linking to hiring roles.
- Key symbols: `HIRING_BANNER_FLAG`, `shouldShowHiringBanner(app)`, `HiringBanner`.
- Dependencies/integration: shown from `Sidebar` only for internal users with feature flag enabled.
- Risks/study notes: hardcoded `http://go/...` link is internal-only by design.

## `sources/perfetto/ui/src/frontend/views/service_worker_status_badge.ts`
- Purpose: sidebar footer badge showing service worker support/install/bypass state and allowing double-click toggle.
- Key symbols: `ServiceWorkerStatusBadge`, local `toggle()` flow, modal confirmation for disabling.
- Dependencies/integration: uses `app.serviceWorkerController`, `navigator.serviceWorker.controller`, sidebar badge CSS, modal UI.
- Risks/study notes: re-enable path calls `ctl.setBypass(false)` without awaiting reload; disable action explicitly reloads and discards current UI state; discoverability is low because toggle is on `ondblclick`.

## `sources/perfetto/ui/src/frontend/views/sidebar.scss`
- Purpose: full sidebar visual system including header, content sections, menu items, footer badges, hide/show animation, and hiring banner.
- Key symbols/config: `.pf-sidebar`, `.pf-sidebar--hidden`, `.pf-sidebar__section--expanded`, `.pf-sidebar__footer`, debug badge color modifiers, branding/channel badges.
- Dependencies/integration: paired with `Sidebar`, `SidebarSection`, `SidebarItem`, footer badges, and asset/theme variables.
- Risks/study notes: sidebar visibility animation depends on fixed `--sidebar-width`; some behavior uses modern selectors like `:has(...)`.

## `sources/perfetto/ui/src/frontend/views/sidebar.ts`
- Purpose: renders the main navigation sidebar, section grouping, built-in trace/support actions, branding, version/footer badges, and visibility animation redraw management.
- Key symbols: `Sidebar`, `getCurrentTraceItems()`, `getConvertTraceItems()`, `getSupportGlobalItems()`, `getSupportTraceItems()`, `GITILES_URL`.
- Dependencies/integration: `AppImpl.sidebar.menuItems`, `SIDEBAR_SECTIONS`, action helpers (`shareTrace`, `downloadTrace`, conversions, metatrace), channel/version metadata, `Animation` + `raf`.
- Risks/study notes: section content is partially synthesized here rather than fully plugin-driven; built-ins mutate item arrays before rendering; animation redraw loop duration is hardcoded to match SCSS.

## `sources/perfetto/ui/src/frontend/views/sidebar_item.ts`
- Purpose: renders a single sidebar link/button item, resolving dynamic fields, command-backed items, disabled reasons, spinners for async actions, and active-page highlighting.
- Key symbols: `SidebarItem`, `pageMatchesHref()`, `valueOrCallback()`, `wrapClickHandler()`.
- Dependencies/integration: command manager lookup from app or trace, router parsing, icons/spinner, sidebar item CSS.
- Risks/study notes: async spinner logic checks `pending` after invoking the action, so a second click can still call the action once before the guard matters; active-page matching intentionally ignores external URLs even if fragments match.

## `sources/perfetto/ui/src/frontend/views/sidebar_section.ts`
- Purpose: collapsible grouping of sidebar menu items with optional leading content.
- Key symbols: `SidebarSection`, `expanded` state, sort by `sortOrder`.
- Dependencies/integration: uses `SidebarItem`, section title/summary from public sidebar metadata.
- Risks/study notes: collapse state is local component memory only; expansion initializes lazily from `defaultCollapsed`.

## `sources/perfetto/ui/src/frontend/views/sidebar_unittest.ts`
- Purpose: unit tests for `pageMatchesHref()`.
- Key symbols: coverage for direct matches, subpages, homepage cases, partial matches, and external links.
- Dependencies/integration: only validates routing comparison logic.
- Risks/study notes: no tests for async item spinner behavior or command/action resolution.

## `sources/perfetto/ui/src/open_perfetto_trace/index.html`
- Purpose: simple demo/manual test page for the standalone `open_perfetto_trace` library.
- Key symbols/config: predefined trace URL `<select>`, local file input, checkboxes for progress/new tab/hide sidebar, inline script calling global `open_perfetto_trace(...)`.
- Dependencies/integration: assumes `open_perfetto_trace_bundle.js` exposes a global function.
- Risks/study notes: purely imperative DOM script; no validation/error UI beyond whatever the library does.

## `sources/perfetto/ui/src/open_perfetto_trace/index.ts`
- Purpose: embeddable library for opening a trace in Perfetto UI, either by posting a `Blob` via hidden form or fetching a URL then posting it.
- Key symbols: `OpenTraceOptions`, `openPerfettoTrace()`, `openTraceBlob()`, `fetchAndOpenTrace()`, `updateProgressDiv()`, `PERFETTO_UI_URL`.
- Dependencies/integration: browser `XMLHttpRequest`, `DataTransfer`, hidden multipart form post to `/_open_trace/<timestamp>`, file-size formatting helper.
- Risks/study notes: `OpenTraceOptions.mode` is typed as required but most call sites shown omit it; hidden inputs blindly serialize option values; progress bar DOM is hand-built and minimally typed.

## `sources/perfetto/ui/src/open_perfetto_trace/tsconfig.json`
- Purpose: TypeScript build config for the standalone open-trace library.
- Key symbols/config: extends `../../tsconfig.base.json`, `outDir` to `../../out/tsc/open_perfetto_trace`, explicit libs `dom` + `es2021`, `esModuleInterop`, `allowSyntheticDefaultImports`.
- Dependencies/integration: excludes generated code under `../gen/`.
- Risks/study notes: isolated tsconfig indicates this library is built separately from the main UI bundle.

## `sources/perfetto/ui/src/plugins/com.android.AndroidAnr/details_panel.ts`
- Purpose: details panel for Android ANR track events, including summary metadata and “go to process” navigation.
- Key symbols: `AnrDetailsPanel`, `AnrInfo`, `load()`, `goToProcess()`.
- Dependencies/integration: uses selection-enriched fields, ad hoc SQL to locate main thread track, `ProcessThreadGroupsPlugin`, `navigate.ts` helpers, `DetailsShell`/`Section`/`Tree`, timestamp/duration widgets.
- Risks/study notes: `load()` trusts extra selection fields by cast rather than schema; SQL is built with `extra.upid` interpolation; navigation falls back from main-thread track to process group URI.

## `sources/perfetto/ui/src/plugins/com.android.AndroidAnr/index.ts`
- Purpose: plugin that exposes `android_anrs` as a slice track and optionally auto-selects/navigates to an ANR based on route args.
- Key symbols/config: `AndroidAnr.id`, `dependencies = [ProcessThreadGroupsPlugin]`, `ANR_TRACK_URI`, route-arg parser `getAnrArgsFromRouteArgs()`, `selectAnr()`, `pinAnrTrack()`.
- Dependencies/integration: includes Perfetto SQL modules `android.anrs` and `android.process_metadata`, registers `SliceTrack` via `SourceDataset`, creates workspace `TrackNode`, uses details panel/navigation helpers.
- Risks/study notes: module-global `anrArgs` stores activation-time route args and is not instance-local; SQL filters interpolate route args directly; `onTraceReady` listener defers selection scroll until the workspace is ready.

## `sources/perfetto/ui/src/plugins/com.android.AndroidAnr/navigate.ts`
- Purpose: shared navigation helpers for finding main-thread tracks and scrolling/selecting ANR-related ranges.
- Key symbols: `findMainThreadTrackUri()`, `scrollToTrackAndSelect()`.
- Dependencies/integration: inspects `trace.currentWorkspace.flatTracks`, track tags `trackIds`, `trace.scrollTo()`, and `trace.selection.selectArea()`.
- Risks/study notes: track lookup assumes relevant track IDs are exposed in tags; zero-duration case uses focus behavior instead of a range viewport.

## `sources/perfetto/ui/src/plugins/com.android.AndroidBinderViz/details_panel.ts`
- Purpose: binder transaction details panel that augments generic slice details with binder interface/method and role.
- Key symbols: `BinderSliceDetailsPanel`, `getBinderTxnDetails()`, `BinderTxnDetails`.
- Dependencies/integration: uses `getSlice()`/`renderDetails()` shared slice helpers, queries `android_binder_txns`, and renders `TrackEventRef`.
- Risks/study notes: role detection is SQL-based from either `binder_txn_id` or `binder_reply_id`; if lookup fails, panel falls back to generic slice details only.

## `sources/perfetto/ui/src/plugins/com.android.AndroidBinderViz/index.ts`
- Purpose: plugin that creates breakdown tracks for binder client/server transaction counts and opens binder-aware details panels.
- Key symbols: `createBinderTransactionTrack()`, `BreakdownTracks`, `BreakdownTrackAggType.COUNT`, `sliceIdColumn`.
- Dependencies/integration: depends on shared `BreakdownTracks` component and `BinderSliceDetailsPanel`; adds resulting tracks to default workspace.
- Risks/study notes: aggregation is built from SQL string fragments for client/server perspectives; `sortTracks: false` preserves backend-provided order.

## `sources/perfetto/ui/src/plugins/com.android.AndroidClientServer/index.ts`
- Purpose: command-only plugin for exploring binder client/server dependency chains starting from a slice.
- Key symbols: command `com.android.ShowClientServerDependencies`, large SQL pipelines creating `__binder_for_slice_<id>` and `__enhanced_binder_for_slice_<id>` temp tables, repeated `addDebugSliceTrack()`.
- Dependencies/integration: requires binder and graph/search SQL modules, uses omnibox prompt for slice ID, and debug track helpers.
- Risks/study notes: heavy use of dynamic SQL/table names from user-provided slice IDs; creates temp tables per invocation and adds one debug track per resulting binder segment, so this can be expensive/noisy.

## `sources/perfetto/ui/src/plugins/com.android.AndroidCujs/index.ts`
- Purpose: plugin/utility set for surfacing Android CUJ jank/latency slices and related blocking calls as debug tracks or query tabs.
- Key symbols: `addJankCUJDebugTrack()`, `addLatencyCUJDebugTrack()`, `generateCujTrackConfig()`, query constants for jank/latency/blocking calls, several registered commands.
- Dependencies/integration: depends on `QueryPagePlugin`, `addDebugSliceTrack`, and specific Perfetto metrics/modules (`android_jank_cuj_init.sql`, `android.critical_blocking_calls`).
- Risks/study notes: `generateCujTrackConfig()` injects CUJ names directly into SQL `IN (...)`; jank setup relies on a precondition query that some code paths must remember to run.

## `sources/perfetto/ui/src/plugins/com.android.AndroidCujs/trackUtils.ts`
- Purpose: tiny helper to focus the UI on a SQL slice selection.
- Key symbols: `focusOnSlice(ctx, sqlSliceId)`.
- Dependencies/integration: delegates to `ctx.selection.selectSqlEvent('slice', ...)`.
- Risks/study notes: despite the comment mentioning adding to current selection and scrolling to track, implementation just calls the centralized selection API.

## `sources/perfetto/ui/src/plugins/com.android.AndroidDesktopMode/index.ts`
- Purpose: plugin exposing Android desktop mode windows as a materialized slice track plus an explicit command to pin it.
- Key symbols: `TRACK_NAME`, `TRACK_URI`, `onTraceLoad()`, `addSimpleTrack()`.
- Dependencies/integration: includes SQL module `android.desktop_mode`, registers `SliceTrack` from `SourceDataset`, and adds a `TrackNode` on command.
- Risks/study notes: package-name resolution does a UID modulo mapping and excludes UID 1000; track is registered on load but only pinned when commanded.

## `sources/perfetto/ui/src/plugins/com.android.AndroidDmabuf/index.ts`
- Purpose: plugin that registers per-process/per-thread and global dmabuf memory tracks.
- Key symbols: plugin dependencies on process/group/TP track plugins, `addGlobalCounter()`, `addGlobalAllocs()`.
- Dependencies/integration: includes SQL module `android.memory.dmabuf`, uses `CounterTrack`, `TraceProcessorCounterTrack`, slice-track factory, and inserts nodes into process/thread or standard memory groups.
- Risks/study notes: per-entity tracks are created by iterating all distinct `upid/utid` rows, which can scale with trace size; global track discovery assumes specific `track.type` values.

## `sources/perfetto/ui/src/plugins/com.android.AndroidGpu/index.ts`
- Purpose: Android-specific post-processing plugin that rewrites certain GPU counter tracks to display rate-delta semantics correctly.
- Key symbols: `isRateDelta()`, `CumulativeSumCounterTrack`, plugin dependencies `[GpuPlugin, TraceProcessorTrackPlugin]`.
- Dependencies/integration: checks Android fingerprint metadata, scans already-registered GPU tracks by tags, re-registers replacement tracks, and retargets workspace nodes to the new URI.
- Risks/study notes: rate-delta detection is explicitly heuristic and described as “extremely hacky”; there is a stray `console.log(gpuCounterTracks)`; track replacement assumes one `trackId` per GPU counter track.

## `sources/perfetto/ui/src/plugins/com.android.AndroidInputLifecycle/android_input_event_source.ts`
- Purpose: query-backed data source that materializes input-event lifecycle chains into UI rows with derived stage latencies and navigation targets.
- Key symbols: `AndroidInputEventSource`, `InputChainRow`, `NavTarget`, `use(sliceId)`, `fetchRows()`, `enrichAllDepths()`, `makeNav()`.
- Dependencies/integration: uses `QuerySlot` for keyed async caching, trace SQL function `_android_input_lifecycle_by_slice_id`, related-event utilities `getTrackUriForTrackId`/`enrichDepths`, and `Time`/`Duration` helpers.
- Risks/study notes: all stage deltas are derived from nullable timestamps, so partial chains are expected; `trackUri` resolution assumes track IDs can be mapped immediately; depth enrichment is a second async pass over collected navigation targets.
