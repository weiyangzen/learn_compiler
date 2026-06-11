## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryLog/query_log.ts`
- Purpose: Mithril UI for a trace engine query log, with per-row expand/collapse and a paginated “show more” tab view.
- Important symbols: `formatMillis()`, `QueryLogRow` (renders status chip, query snippet/full text, copy button), `QueryTab` (`PAGE_SIZE = 100`, reverses `trace.engine.queryLog`, clear action via `trace.engine.clearQueryLog()`).
- Dependencies/integration: consumes `Trace`, `QueryLog`, `DetailsShell`, `Button`, `Chip`, `CopyToClipboardButton`; intended as a plugin-facing details panel over engine query execution history.
- Risks/study notes: `assertExists(ql.query)` makes missing query text fatal; row open state is component-local and can reset on remount/reorder; reverse+slice copies the whole log each render.

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryLog/styles.scss`
- Purpose: layout and table styling for the query log, including compact metadata columns and expandable SQL body styling.
- Important selectors: `.pf-query-log-table`, `.pf-query-log-snippet`, `.pf-query-log-expanded > td`, `.pf-query-log-full`.
- Dependencies/integration: assumes the DOM structure from `query_log.ts`, especially six-column ordering and `pf-expanded` row class.
- Risks/study notes: comments do not match the TS column order exactly; styling relies on `nth-child()` column positions, so markup changes are brittle.

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/index.ts`
- Purpose: plugin bootstrap/state manager for the SQL query page, query results tab, omnibox mode, persistence, and page/tab registration.
- Important symbols/config: `QUERY_TABS_STORAGE_KEY`, Zod schemas for persisted tabs, `QueryPagePlugin.queryTabPersistenceSetting`, `saveTabsToStorage()/loadTabsFromStorage()`, debounced save, editor tab lifecycle handlers, omnibox `':'` mode, `dev.perfetto.SwitchToQueryMode`.
- Dependencies/integration: depends on `runQueryForQueryTable`, `QueryPage`, `QueryResultsTab`, `ResultsTable`, `queryHistoryStorage`, `SqlModulesPlugin`, `Trace.tabs/pages/sidebar/omnibox/commands`.
- Risks/study notes: persistence is guarded by a setting but uses raw `localStorage`; `onExecute` lacks `try/finally`, so thrown query errors could leave `isLoading=true`; cached `DataSource` is keyed only by response object identity.

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/query_page.scss`
- Purpose: primary layout styling for the query page, editor/results split, sidebar tabs, query history, and table list/details UI.
- Important selectors: `.pf-query-page__editor-tabs`, `__editor-panel`, `__results-panel`, `__history`, `.pf-simple-table-list*`.
- Dependencies/integration: matches the BEM-style class names used by `query_page.ts` and `table_list.ts`; also styles hover-only copy/query controls.
- Risks/study notes: several height calculations assume fixed tab bar geometry; table-list hover visibility is CSS-driven, so DOM/class changes affect discoverability.

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/query_page.ts`
- Purpose: main SQL workbench UI with editor tabs, result panes, history/tables sidebar, SQL formatting, and internal-user SQL Agent affordances.
- Important symbols/config: `QueryEditorTab`, `QueryPageAttrs`, per-tab `dataSources`/`prevQueryResults` caches, lazy `syntaqlite.Engine` loader pointing at `assets/syntaqlite-*.wasm/js`, `formatSql()`, `HIDE_PERFETTO_SQL_AGENT_BANNER_KEY`.
- Dependencies/integration: uses `Editor`, `ResultsTable`, `QueryHistoryComponent`, `TableList`, `SqlModulesPlugin`, `Trace.selection.navigate`, `SplitPanel`, `Tabs`.
- Risks/study notes: formatter engine is cached but never explicitly disposed; SQL Agent links are hardcoded `http://go/...` internal URLs; result pane assumes `dataSource!` is present when success data exists.

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/query_result_tab.ts`
- Purpose: ephemeral tab implementation that runs one query on creation and renders its results independently of the full query page.
- Important symbols: `QueryResultsTab`, `loadData()`, `getTitle()` row-count suffix, `isLoading()`.
- Dependencies/integration: uses `runQueryForQueryTable`, `InMemoryDataSource`, `ResultsTable`, `Trace.selection.selectSqlEvent`.
- Risks/study notes: async `loadData()` is fire-and-forget and does not trigger an explicit redraw here; title row count uses `rows.length`, not `totalRowCount`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/results_table.scss`
- Purpose: minimal styling for reusable query results output, mainly fill-height behavior and error presentation.
- Important selectors: `.pf-results-table--fill-height`, `__error`, `__error-icon`.
- Dependencies/integration: tied to `ResultsTable` DOM structure in `results_table.ts`.
- Risks/study notes: intentionally small; most table rendering behavior is delegated to `DataGrid`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/results_table.ts`
- Purpose: reusable query-results renderer supporting error state, `DataGrid` success state, export/debug-track actions, multi-statement warning, and clickable `id` columns.
- Important symbols/config: `ID_TABLE_OPTIONS`, `ResultsData` union, `selectedIdTable`, `renderIdCell()`, `resolveIdTable()/detectAutoTable()/isSliceish()`.
- Dependencies/integration: uses `DataGrid`, `AddDebugTrackMenu`, schema registry types, `Trace`, `Anchor`, `PopupMenu`, `Popup`.
- Risks/study notes: auto ID linking only recognizes a slice-like shape (`id/ts/dur/track_id`); `bigint` IDs are narrowed with `Number()`, which can lose precision for large values; disabled-tags bug is visible in Chrome page, not here.

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/styles.scss`
- Purpose: SCSS entrypoint for the query page plugin.
- Important symbols: `@import "query_page";`, `@import "results_table";`.
- Dependencies/integration: controls inclusion order for query page and results table styles.
- Risks/study notes: no logic; style layering depends on import order.

## `sources/perfetto/ui/src/plugins/dev.perfetto.QueryPage/table_list.ts`
- Purpose: searchable SQL table/module browser with accordion details, copy helpers, and one-click “query this table” generation.
- Important symbols: `TableList`, `TableContent`, `generateQuery()`, `FilteredTable`, fuzzy-highlight rendering via `FuzzyFinder`.
- Dependencies/integration: depends on `SqlModules`/`SqlTable`, `perfettoSqlTypeIcon()/perfettoSqlTypeToString()`, `CopyToClipboardButton`, `Accordion`, `TextInput`.
- Risks/study notes: fuzzy search is recreated on each render; generated queries always end with `LIMIT 1000` and optional `INCLUDE PERFETTO MODULE ...;`, which is good scaffolding but not context-aware.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/adb_device.ts`
- Purpose: transport-agnostic abstract ADB device base class exposing stream creation and a convenience `shell()` helper.
- Important symbols: abstract `createStream()`, `close()`, concrete `shell()` using `ResizableArrayBuffer`, `defer()`, `utf8Decode()`.
- Dependencies/integration: shared by WebUSB and WebSocket/Web Device Proxy ADB implementations; all higher-level tracing code depends on this abstraction.
- Risks/study notes: `shell()` waits only for stream close, so misbehaving commands that never close will hang.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/adb_msg.ts`
- Purpose: encode/decode helpers for raw ADB protocol headers/payload framing.
- Important symbols/config: `ADB_MSG_SIZE`, `parseAdbMsgHdr()`, `encodeAdbMsg()`, `encodeAdbData()`, `generateChecksum()`, `adbMsgToString()`.
- Dependencies/integration: used by WebUSB ADB transport; validates command magic/checksum invariants.
- Risks/study notes: `cmdChecksum` and `magic` both read offset 20; assertions still validate the complement relation, but the duplicated variable naming is confusing for maintenance.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/adb_platform_checks.ts`
- Purpose: common Android-target preflight checks shared across ADB transports.
- Important symbols: async generator `checkAndroidTarget()`, checks for SDK level, `traced` process presence, traced service version/state.
- Dependencies/integration: depends on `AdbDevice.shell()` and `getAdbTracingServiceState()`, yields `PreflightCheck` objects consumed by recording UI.
- Risks/study notes: API level parsing assumes `getprop` output is numeric; `if (svcStatus === undefined)` is dead-looking because the function returns `Result`, not `undefined`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/adb_tracing_session.ts`
- Purpose: ADB-specific bridge from a connected `AdbDevice` to Perfetto `TracingProtocol`/`ConsumerIpcTracingSession`.
- Important symbols/config: mutable module-global `tracedSocket`, `setTracedSocket()`, `createAdbTracingSession()`, `getAdbTracingServiceState()`, abstract-vs-filesystem socket address formatting.
- Dependencies/integration: central entrypoint used by all ADB targets and configured from plugin settings in `index.ts`.
- Risks/study notes: global `tracedSocket` creates implicit ordering/global-state coupling; error messages include the currently configured socket path.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/web_device_proxy/wdp_schema.ts`
- Purpose: Zod schemas/types for Web Device Proxy `/track-devices-json` responses.
- Important symbols: `WDP_DEVICE_SCHEMA`, `WDP_TRACK_DEVICES_SCHEMA`, inferred `WdpTrackDevicesResponse`, `WdpDevice`.
- Dependencies/integration: consumed by WDP target provider and target update handling.
- Risks/study notes: schema models only the documented response variants visible here; unknown proxy states will fail validation rather than degrade gracefully.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/web_device_proxy/wdp_target.ts`
- Purpose: `RecordingTarget` implementation for Android tracing via Google Web Device Proxy.
- Important symbols: `WebDeviceProxyTarget`, `deviceReady()`, `connectIfNeeded()` with popup authorization flow, `updateWdpState()`, `startTracing()/getServiceState()`.
- Dependencies/integration: wraps `AdbWebsocketDevice` in `WEB_DEVICE_PROXY` mode, reuses Android preflight/tracing-session helpers, uses `AsyncLazy`.
- Risks/study notes: authorization recovery is timed with a fixed 250 ms delay; current readiness logic only accepts `proxyStatus=ADB` and `adbStatus=DEVICE`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/web_device_proxy/wdp_target_provider.ts`
- Purpose: target provider that maintains the global `/track-devices-json` websocket and maps WDP device state into `WebDeviceProxyTarget` instances.
- Important symbols/config: `WDP_URL`, `trackDevicesConn`, `connectIfNeeded()`, `destroyTrackDevicesConnection()`, `onTrackDevicesResponse()`.
- Dependencies/integration: uses `AsyncWebsocket`, `AsyncLazy`, popup-based origin allowlisting, Zod schema validation, provider `onTargetsChanged`.
- Risks/study notes: parsing errors on future messages are only logged; target cleanup relies on response deltas; hardcoded localhost ports are operational assumptions.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/web_device_proxy/wdp_websocket_stream .ts`
- Purpose: byte-stream adapter for per-device WDP websockets, handling both binary frames and legacy Windows JSON/base64 frames.
- Important symbols: `WdpWebSocketStream`, inline Zod schema `{response: string}`, `connected`, `write()`, `close()`.
- Dependencies/integration: used by `AdbWebsocketDevice` when mode is `WEB_DEVICE_PROXY`.
- Risks/study notes: `safeParse()` result is not checked before `assertExists(parsed.data)`, so malformed JSON frames become assertion failures; the manifest path includes a suspicious embedded space before `.ts`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/websocket/adb_websocket_device.ts`
- Purpose: ADB-over-WebSocket transport implementing `AdbDevice` for both Perfetto `websocket_bridge` and WDP per-stream sockets.
- Important symbols: `AdbWebsocketMode`, `connect()/connectToTransport()`, `createStream()`, `connected`, `close()`.
- Dependencies/integration: uses `AsyncWebsocket`, `adbCmdAndWait()`, `WebSocketStream`, `WdpWebSocketStream`, and is the core transport for WebSocket/WDP targets.
- Risks/study notes: one transport socket tracks connectivity, but every stream creates a new websocket; stream list is only appended/closed, not pruned on individual remote close events here.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/websocket/adb_websocket_target.ts`
- Purpose: `RecordingTarget` for Android tracing via local `websocket_bridge`.
- Important symbols: `AdbWebsocketTarget`, lazy `connectIfNeeded()`, preflight `WebSocket connection`, `startTracing()/disconnect()/getServiceState()`.
- Dependencies/integration: thin wrapper over `AdbWebsocketDevice` in `WEBSOCKET_BRIDGE` mode plus shared Android checks.
- Risks/study notes: disconnected state is inferred from lazy wrapper presence plus transport health; name/id come from discovery-time model/serial only.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/websocket/adb_websocket_target_provider.ts`
- Purpose: provider that discovers ADB devices through `websocket_bridge` and exposes them as targets.
- Important symbols/config: `wsHost = '127.0.0.1:8037'`, `refreshTargets()`, `listAdbdDevices()` via `host:devices-l`, `wsUrl` getter.
- Dependencies/integration: uses `AsyncWebsocket`, `adbCmdAndWait()`, `EvtSource`, `websocketInstructions()`.
- Risks/study notes: parser expects `model:` in `host:devices-l` output and warns otherwise; provider refresh is pull-based via `listTargets()`, not event-driven from bridge.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/websocket/adb_websocket_utils.ts`
- Purpose: low-level ADB service command helper over the WebSocket transport.
- Important symbols: `adbCmdAndWait()`, ADB `OKAY`/`FAIL` header handling, hex-length decoding.
- Dependencies/integration: used by transport connection setup and target discovery.
- Risks/study notes: assumes string-framed websocket reads with exact lengths; malformed hex length fails via assertion.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_key.ts`
- Purpose: browser-side ADB RSA key handling: generate, serialize, sign auth tokens, and encode the Android public-key wire format.
- Important symbols/config: `AdbKey`, 2048-bit RSA constants, `generateNewKeyPair()`, `sign()`, `getPublicKey()`, `bigIntToFixedByteArray()`.
- Dependencies/integration: uses WebCrypto JWK export plus `jsbn-rsa` for RSA math/formatting, and feeds WebUSB ADB auth.
- Risks/study notes: uses SHA-1-era ADB auth format by protocol requirement; key material is fully serializable JSON and must be handled carefully by callers.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_key_manager.ts`
- Purpose: cached/browser-persisted ADB key lookup and creation policy for WebUSB auth.
- Important symbols/config: `KEY_IN_MEMORY_TIMEOUT` (30 min), `getOrCreateKey()`, `storeKeyInBrowserCredentials()`, `hasPasswordCredential()`.
- Dependencies/integration: uses `AsyncLazy`, browser Credentials API, `assetSrc()` for credential icon, `AdbKey`.
- Risks/study notes: falls back to `confirm()` UX for regeneration; stored credential access behavior depends on browser PasswordCredential support and silent-access policy.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_device.ts`
- Purpose: full ADB-over-WebUSB transport, including connection/auth handshake, stream lifecycle, RX loop, TX queueing, and raw ADB framing.
- Important symbols/config: version constants, `connect()`, `createStream()`, `streamWrite()/streamClose()`, `usbRxLoop()`, `recvMsg()/send()`, auth flow with `AUTH TOKEN/SIGNATURE/PUBKEY`.
- Dependencies/integration: depends on `AdbKeyManager`, `adb_msg.ts`, `AdbWebusbStream`, WebUSB interface discovery helpers, modal UI for authorization prompt.
- Risks/study notes: complex state machine; queued stale ADB frames are explicitly tolerated; TX queue matching by local/remote stream IDs is critical; async failures in RX loop disconnect the device globally.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_stream.ts`
- Purpose: per-service ADB stream abstraction on top of `AdbWebusbDevice`.
- Important symbols: state machine `CONNECTED | CLOSING | CLOSED`, `write()`, `close()`, `notifyClose()`.
- Dependencies/integration: created and driven by `AdbWebusbDevice`, exposes the generic `ByteStream` API.
- Risks/study notes: writes after close are silently ignored; correct close signaling depends on transport callbacks invoking `notifyClose()`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_target.ts`
- Purpose: `RecordingTarget` wrapper for a paired WebUSB Android device.
- Important symbols: `connectIfNeeded()`, `id` via `usbDeviceToStr()`, `name` from `USBDevice` metadata, shared tracing/session methods.
- Dependencies/integration: thin integration over `AdbWebusbDevice`, `AdbKeyManager`, shared Android target checks.
- Risks/study notes: `USBDevice` product/serial strings are used directly for display and identity.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_target_provider.ts`
- Purpose: provider for paired/pairable WebUSB Android devices.
- Important symbols: `adbKeyMgr`, `pairNewTarget()`, `refreshTargets()`, navigator USB connect/disconnect listeners.
- Dependencies/integration: uses `navigator.usb`, `ADB_DEVICE_FILTER`, `getAdbWebUsbInterface()`, `AdbWebusbTarget`, `EvtSource`.
- Risks/study notes: only previously paired devices appear in `getDevices()`; typos like `triggerOnTrgetsChanged` are cosmetic but indicate lightly-polished codepaths.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/adb_webusb_utils.ts`
- Purpose: WebUSB ADB interface discovery and stable device-key construction.
- Important symbols/config: `ADB_DEVICE_FILTER`, `AdbUsbInterface`, `usbDeviceToStr()`, `getAdbWebUsbInterface()`.
- Dependencies/integration: shared by WebUSB provider/target/device.
- Risks/study notes: requires `serialNumber`; interface matching is strict on class/subclass/protocol and bulk in/out endpoints.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/adb/webusb/credentials_interfaces.d.ts`
- Purpose: local TypeScript DOM type augmentation for `PasswordCredential`, missing in the project’s targeted lib.dom version.
- Important symbols: `PasswordCredentialData`, `PasswordCredential`, `PasswordCredentialRequestOptions`, trailing `export {}` to force module context.
- Dependencies/integration: unblocks `adb_key_manager.ts`.
- Risks/study notes: purely compile-time surface; must stay aligned with actual browser API shape.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/chrome/chrome_extension_target.ts`
- Purpose: `RecordingTarget` for browser tracing via a Chrome extension.
- Important symbols/config: fixed `EXTENSION_ID`, `connectIfNeeded()`, `trackEventDescriptorPromise`, extension message dispatch, `invokeExtensionMethod()`, `emitsCompressedtrace`.
- Dependencies/integration: uses `chrome.runtime.Port`, protobuf decode helpers, `ChromeExtensionTracingSession`, and converts descriptors into a synthetic tracing service state.
- Risks/study notes: extension existence is inferred indirectly through version reply vs disconnect; message handling is version-gated for categories vs full descriptor.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/chrome/chrome_extension_target_provider.ts`
- Purpose: provider exposing a single Chrome-extension-backed target for Chrome/ChromeOS.
- Important symbols: singleton `ChromeExtensionTarget`, `listTargets(platform)`, passthrough `getTrackEventDescriptor()`.
- Dependencies/integration: used by plugin bootstrap and Chrome record page.
- Risks/study notes: `runPreflightChecks()` is empty here, so target-specific checks must come from the target itself.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/chrome/chrome_extension_tracing_session.ts`
- Purpose: tracing session state machine for the Chrome extension transport.
- Important symbols: `_state`, `logs`, `traceBuf`, `pendingBufferUsage`, `start()/stop()/cancel()`, `onExtensionMessage()`, unsupported `snapshot()`.
- Dependencies/integration: protobuf request/response structures, `ChromeExtensionTarget.invokeExtensionMethod()`, `ResizableArrayBuffer`.
- Risks/study notes: extension protocol quirks are documented inline; `EnableTracingResponse` immediately requests `ReadBuffers` and flips to `STOPPING`, so session semantics are extension-defined rather than generic Perfetto IPC.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/config/config_interfaces.ts`
- Purpose: core type contracts for record subpages, probes, and probe settings.
- Important symbols: `RecordSubpage` discriminated union (`PROBES_PAGE`/`SESSION_PAGE`/`GLOBAL_PAGE`), `RecordProbe`, `ProbeSetting`, `supportsPlatform()`.
- Dependencies/integration: foundational API used by page modules, config manager, and recording UI.
- Risks/study notes: comments clearly distinguish shareable session state vs local-only global state; probe IDs must remain stable for serialization.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/config/config_manager.ts`
- Purpose: state holder and TraceConfig generation orchestrator for enabled probes and their dependencies.
- Important symbols: `probesById`, `_traceConfig`, `enabledProbes`, `indirectlyEnabledProbes`, `setProbeEnabled()`, `genTraceConfig()`, `serializeProbes()/deserializeProbes()`, `getProbesOrderedByDep()`.
- Dependencies/integration: uses `TraceConfigBuilder`, `supportsPlatform()`, serialization schemas, probe `genConfig()` hooks.
- Risks/study notes: dependency ordering is recursive and cycle-checked; serialization only records enabled probes and setting state, not explicit disabled state.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/config/config_sharing.ts`
- Purpose: share-record-config flow that uploads a session config JSON and shows a permalink.
- Important symbols: `SHARE_SUBPAGE = 'share'`, `shareRecordConfig()`, `GcsUploader`, modal with `CopyableLink`.
- Dependencies/integration: expects a `RecordSessionSchema` and uses browser `confirm()` plus GCS upload helper.
- Risks/study notes: deliberately warns that generated links are public and undeletable; sharing is session-config only, not global plugin state.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/config/trace_config_builder.ts`
- Purpose: mutable builder for protobuf `TraceConfig` assembled from higher-level probes.
- Important symbols/config: `FTRACE_DS`, `DEFAULT_BUFFER_ID`, record/buffer mode types, `addDataSource()/addBuffer()`, helper mutators for ftrace/atrace/track_event, `toTraceConfig()`.
- Dependencies/integration: used by every probe and by buffer config/session pages.
- Risks/study notes: data sources are keyed by `name + targetBufId`, so the same DS name can exist once per buffer target; buffer ordering matters because `targetBuffer` is positional at serialization time.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/index.ts`
- Purpose: plugin entrypoint for Record Trace V2: settings, route/sidebar registration, recording manager lazy construction, provider/page registration.
- Important symbols: plugin id, `recordingMgr` singleton, traced-socket setting, `getRecordingManager()`, disconnect command.
- Dependencies/integration: wires together ADB WebUSB/WebSocket/WDP, Chrome extension, traced-over-websocket, and all record subpages.
- Risks/study notes: explicitly acknowledges global-state coupling via `setTracedSocket()`; `recordingMgr` is exposed on `window` for debugging.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/byte_stream.ts`
- Purpose: minimal abstract byte-stream contract with `onData`/`onClose` callbacks.
- Important symbols: abstract `connected`, `write()`, `close()`.
- Dependencies/integration: common foundation for ADB streams and tracing protocol transports.
- Risks/study notes: callback assignment is manual and untyped beyond `Uint8Array`; backpressure is not represented.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/connection_check.ts`
- Purpose: types for transport/provider preflight diagnostics.
- Important symbols: `WithPreflightChecks`, `PreflightCheckResult`, `PreflightCheck`.
- Dependencies/integration: used by targets/providers to surface actionable setup status to the record UI.
- Risks/study notes: `remediation` supports custom Mithril UI, but most current implementations only populate `status`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/recording_target.ts`
- Purpose: contract for a traceable device/session endpoint.
- Important symbols: `RecordingTarget`, `emitsCompressedtrace?`, `getServiceState()`, `disconnect()`, `startTracing()`.
- Dependencies/integration: implemented by ADB, Chrome extension, and other transport targets.
- Risks/study notes: transport implementations must also supply preflight checks and a `TracingSession`.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/recording_target_provider.ts`
- Purpose: contract for discovery providers that enumerate recording targets for one transport.
- Important symbols: `RecordingTargetProvider`, `supportedPlatforms`, `onTargetsChanged`, `listTargets()`, optional `pairNewTarget()`.
- Dependencies/integration: consumed by `RecordingManager`.
- Risks/study notes: interface expects `listTargets(platform)`, but some concrete providers ignore the parameter because their platform is fixed.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/target_platform.ts`
- Purpose: canonical platform registry for recording flows.
- Important symbols: `TARGET_PLATFORMS`, `TargetPlatformId`.
- Dependencies/integration: used across probes, providers, targets, and UI routing.
- Risks/study notes: platform ids are literal-type-derived from the exported constant array.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/interfaces/tracing_session.ts`
- Purpose: contract for active tracing sessions returned by targets.
- Important symbols: `TracingSession`, `TracingSessionState`, `TracingSessionLogEntry`, `snapshot()`.
- Dependencies/integration: implemented by Chrome extension session and likely IPC sessions outside this subset.
- Risks/study notes: snapshot support is optional by behavior, not type; unsupported implementations return an error result.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/advanced.ts`
- Purpose: advanced recording subpage defining extra ftrace tuning and process/thread association probes.
- Important symbols/config: `ADV_PROC_ASSOC_PROBE_ID`, `ADV_PROC_ASSOC_BUF_ID`, `PROC_STATS_DS_NAME`, `ADV_FTRACE_PROBE_ID`, `ftraceCfg()`, `procThreadAssociation()`.
- Dependencies/integration: uses `Toggle`, `Slider`, `TypedMultiselect`, `TraceConfigBuilder`; other probes depend on these IDs.
- Risks/study notes: process/thread association allocates a derived auxiliary buffer sized from the default buffer; advanced ftrace settings mutate the shared `linux.ftrace` config directly.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/android.ts`
- Purpose: Android-specific probes for atrace, logcat, frame timeline, game interventions, network tracing, and statsd atoms.
- Important symbols/config: `atrace()`, `logcat()`, `frameTimeline()`, `gameInterventions()`, `netTracing()`, `statsdAtoms()`, large `ATRACE_CATEGORIES` preset map.
- Dependencies/integration: relies on protobuf enums, `splitLinesNonEmpty()`, sliders/toggles/textareas/multiselect widgets, `TraceConfigBuilder` helpers.
- Risks/study notes: raw statsd atom IDs are `parseInt()`ed without validation; atrace “all apps” disables the text area via widget attrs mutation.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/buffer_config_page.ts`
- Purpose: session page for recording mode, buffer sizing, duration, long-trace file limits, flush period, and compression.
- Important symbols/config: `bufferConfigPage()`, `BufferConfigPage`, sliders for buffer/duration/file size/flush, optional compression toggle, mode radio buttons.
- Dependencies/integration: reads/writes `recMgr.recordConfig.traceConfig`, serializes into `ProbesSessionSchema`, uses asset images and `Toggle`.
- Risks/study notes: widget instances are initialized from constructor-time state, so target changes affecting compression capability may require remount; `LONG_TRACE` auto-extends default duration to 6h if unchanged.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/chrome.ts`
- Purpose: Chrome browser recording subpage and complex category-selection widget for extension-provided/builtin categories, tags, presets, and privacy filtering.
- Important symbols/config: `chromeRecordSection()`, `chromeProbe()`, `ChromeCategoriesWidget`, `GROUPS`, `BUILTIN_CATEGORIES`, `DISABLED_PREFIX`, `TRACING_EXTENSION_URL`.
- Dependencies/integration: uses `TrackEventDescriptor` categories, multi-select widgets, chips, callouts, icons, privacy toggle, and builds both `track_event` and Chromium-specific data sources.
- Risks/study notes: `disabledTags` are mistakenly pushed into `enabledTags` when building `trackEventConfig`, likely a functional bug; runtime categories are fetched once and merged with existing selection state; builtin category list is explicitly version-stamped in comments.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/cpu.ts`
- Purpose: CPU-focused probes for coarse usage polling, scheduling detail, CPU frequency/idle, and syscall tracing.
- Important symbols/config: `PROC_POLL_DS`, `cpuUsage()`, `sched()`, `cpuFreq()`, `syscalls()`, dependencies on advanced probes.
- Dependencies/integration: uses protobuf `SysStatsConfig` enums, `Slider`, `TraceConfigBuilder`, and shared advanced probe IDs.
- Risks/study notes: scheduling and syscall probes are pure ftrace-event enablers; `cpuUsage()` and `cpuFreq()` both mutate the same `linux.sys_stats` datasource config.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/gpu.ts`
- Purpose: GPU-focused probes for frequency, memory, work period, render stages, and Mali-specific counters/fence events.
- Important symbols/config: `gpuFreq()`, `gpuMemory()`, `gpuWorkPeriod()`, `gpuRenderStages()`, `gpuMaliCounters()`, `gpuMaliFenceEvents()`.
- Dependencies/integration: generates ftrace and dedicated GPU data source configs through `TraceConfigBuilder`.
- Risks/study notes: Mali counters use a very large hardcoded counter ID list and a fixed polling period; render-stages/mali descriptions embed operational instructions but enforcement is external.

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/instructions_page.ts`
- Purpose: global page that converts the current generated trace config to textproto and shows platform-specific command-line instructions.
- Important symbols: `instructionsPage()`, `InstructionsPage`, `traceConfigToTxt()`, per-platform `cmdline`/`docsLink` selection.
- Dependencies/integration: depends on `RecordingManager.genTraceConfig()`, protobuf encoding, `CodeSnippet`, `Anchor`.
- Risks/study notes: generated instructions reflect only current platform assumptions and current config; Chrome/CrOS explicitly notes lack of cmdline support in this UI path.
