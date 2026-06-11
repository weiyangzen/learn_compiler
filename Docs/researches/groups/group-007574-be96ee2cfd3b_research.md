## `sources/perfetto/ui/src/base/number_format.ts`
Purpose: central numeric/unit formatter that dispatches by unit string or alias via `formatNumber()`. Important symbols: `FORMATTERS`, `UNIT_ALIASES`, `formatStandard`, `formatBytes`, `formatSeconds`, `toEngineeringNotation`, and legacy `toLabelAndPrefix`; all rely on prefix tables plus 3-significant-figure `fmt()`. Dependencies/integration: standalone utility for UI-facing display strings. Risks/study notes: byte formatting is explicitly decimal, not IEC; seconds only allow sub-second SI prefixes; fallback behavior is engineering notation for unsupported ranges/units, and `W` formatting yields `KW` rather than `kW` because prefixes use uppercase `K`.

## `sources/perfetto/ui/src/base/number_format_unittest.ts`
Purpose: locks the formatter contract across engineering notation, unit-aware formatting, aliases, and fallback paths. Important coverage: threshold behavior around prefix ranges, no-unit output, bytes without sub-byte prefixes, seconds without `Ms/Gs`, and unknown-unit appending. Risks/study notes: tests intentionally encode current textual conventions, including uppercase `K` and decimal byte units, so UI string changes will be high-churn.

## `sources/perfetto/ui/src/base/object_utils.ts`
Purpose: loose object/tree helpers plus lightweight equality/type guards. Important symbols: `getPath()` returns nested values or `undefined`, `setPath()` mutates only the terminal node and throws if intermediate nodes are missing or path is empty, `shallowEquals()`, `isString()`, and `isEnumValue()`. Dependencies/integration: uses `assertExists` and `exists`; `store.ts` depends on path helpers for sub-store projection. Risks/study notes: `setPath()` does not auto-create intermediate objects despite the comment wording, and `shallowEquals()` is reference-based for nested values.

## `sources/perfetto/ui/src/base/object_utils_unittest.ts`
Purpose: verifies path traversal/mutation and the shallow equality contract. Important coverage: empty-path `getPath()` returning the root object, `setPath()` allowing only terminal creation, and `shallowEquals()` distinguishing nested reference identity. Study note: tests clarify real `setPath()` semantics better than the source comment.

## `sources/perfetto/ui/src/base/perfetto_sql_lang/language.ts`
Purpose: lazy-initialized CodeMirror/Lezer language support for Perfetto SQL. Important symbols: cached `LRLanguage`, `perfettoSql()` returning `LanguageSupport`, parser configuration for indentation/folding/highlighting, and debug helper `parseAndPrintTree()`. Dependencies/integration: imports `@codemirror/language`, `@lezer/highlight`, `@lezer/common`, and compiled `perfetto_sql.grammar`; intended for editor surfaces and test/debug scenarios. Risks/study notes: lazy init is deliberate to reduce test/import overhead; `parseAndPrintTree()` logs to console and is debug-only.

## `sources/perfetto/ui/src/base/perfetto_sql_lang/perfetto_sql.grammar.d.ts`
Purpose: declaration shim for Vite-generated Lezer grammar modules. Important symbols: exported `parser: LRParser`. Integration role: lets TypeScript typecheck imports of `*.grammar` modules compiled at build time. Risk: runtime/build correctness depends on the Vite Lezer plugin, not on this file.

## `sources/perfetto/ui/src/base/popup_window.ts`
Purpose: open a popup-style tab and resolve whether it closed successfully before timeout. Important symbols: `PopupArgs`, `showPopupWindow()`, `DEFAULT_TIMEOUT_MS`, polling via `setInterval`. Dependencies/integration: uses browser `window.open`, `performance.now`, and local `defer()`. Risks/study notes: closure is inferred by polling `popup.closed`; blocked popups and timeout both resolve `false`, and the returned object is treated as a promise-like deferred.

## `sources/perfetto/ui/src/base/proto_utils_wasm.ts`
Purpose: browser-side proto<->textproto conversion using the same C++/WASM implementation as CLI/backend tooling. Important symbols: generic `pbToText()`, `textToPb()`, conversion APIs for `TraceConfig` and `TraceSummarySpec`, and `initWasmOnce()` singleton initialization. Dependencies/integration: pulls protobuf encoders from `../protos`, loads `proto_utils.wasm` via `assetSrc()`, instantiates Emscripten module `../gen/proto_utils`, and uses `Result`, UTF-8 helpers. Risks/study notes: all conversions share one fixed-size WASM buffer and throw/return errors when input exceeds it; ABI contract depends on exported C symbols like `proto_utils_buf_size` and `trace_config_pb_to_txt`.

## `sources/perfetto/ui/src/base/query_slot.ts`
Purpose: bridge async query execution into synchronous Mithril render loops with stale-data retention and serialized execution. Important symbols: `SerialTaskQueue`, `QuerySlot<T>`, `QUERY_CANCELLED`, `CancellationSignal`, `retainOn`, `enabled`, async-disposable detection and cleanup. Dependencies/integration: tightly coupled to Mithril via `m.redraw()` and to stable keying via `stringifyJsonWithBigints`; intended for UI panels/tracks sharing temp-table-sensitive backends. Risks/study notes: pending-task replacement is keyed by slot object, not query key; errors are rethrown on next `use()` for the same key; stale comparison is field-by-field JSON-string-based and only intended for JSON-compatible keys.

## `sources/perfetto/ui/src/base/query_slot_unittest.ts`
Purpose: exhaustively specifies queueing, caching, disposal, stale retention, cancellation, and error-path behavior for `QuerySlot`. Important coverage: first/last-wins scheduling, shared executor serialization, `enabled`, `retainOn`, `AsyncDisposable` disposal ordering, explicit `QUERY_CANCELLED`, and cancellation signals. Study note: tests show disposal is scheduled through the same queue to remain ordered with in-flight queries.

## `sources/perfetto/ui/src/base/rand.ts`
Purpose: deterministic pseudo-random generator matching C++ `minstd_rand0`-style behavior for reproducible tests/data. Important symbols: `RandState`, global fallback state, `pseudoRand()`, and fixed LCG constants. Integration role: used by tests such as resizable buffer merge validation. Risk: comment says “Match C++ minstd_rand0” but `INCREMENT = 1` differs from the classic zero-increment Park-Miller form, so compatibility should be treated as project-local, not assumed external parity.

## `sources/perfetto/ui/src/base/rate_limiters.ts`
Purpose: minimal rate-limiting wrappers. Important symbols: `ratelimit()` schedules at most one delayed call per interval; `debounce()` waits for inactivity. Dependencies/integration: browser timers only. Risks/study notes: wrappers drop arguments and `this`, `ratelimit()` executes delayed trailing-only behavior, and the `inProgess` typo is cosmetic but visible.

## `sources/perfetto/ui/src/base/registry.ts`
Purpose: generic keyed registry with duplicate protection and disposable registrations. Important symbols: `Registry<T>`, `Registry.kindRegistry()`, `register()`, `get()/tryGet()/has()`, iteration support, and `RegistryError`. Dependencies/integration: relies on `Disposable`/`Symbol.dispose` semantics for unregister handles. Risks/study notes: `get()` throws on misses by design; `unregisterAllForTesting()` is explicitly test-oriented state reset.

## `sources/perfetto/ui/src/base/registry_unittest.ts`
Purpose: verifies registry lookup, collision handling, missing-key errors, and iteration. Important coverage: `kindRegistry` convenience path and runtime duplicate enforcement. Study note: no test covers disposal-based unregister, so that contract is source-only in this subset.

## `sources/perfetto/ui/src/base/renderer.ts`
Purpose: backend-agnostic rendering contract and shared layout/buffer types for high-performance track/chart drawing. Important symbols: pattern flags, `RowLayout`, `rowTopFromLayout()`, `rowHeightFromLayout()`, columnar buffer interfaces (`SliceBuffers`, `StepAreaBuffers`, `MarkerBuffers`), and `Renderer` methods for transforms, clipping, and batched primitives. Dependencies/integration: type-only links to `color` and `geom`; intended to be implemented by Canvas2D/WebGL renderers elsewhere. Risks/study notes: comments encode data-space vs screen-space expectations and are effectively part of the interface contract.

## `sources/perfetto/ui/src/base/resizable_array_buffer.ts`
Purpose: append-only byte buffer with explicit size/capacity management and growth strategy optimized for large payloads. Important symbols: `append`, `shrink`, `clear`, `get`, `grow`, and `assertTrue` guards. Integration role: useful for binary assembly without repeated reallocations. Risks/study notes: growth doubles until 32 MiB then grows linearly by 32 MiB; `get()` returns a view, not a copy.

## `sources/perfetto/ui/src/base/resizable_array_buffer_unittest.ts`
Purpose: validates append/clear correctness and deterministic bulk merging under varied batch sizes. Important coverage: random-but-reproducible data assembly via `pseudoRand`. Study note: tests emphasize logical concatenation correctness more than capacity-growth internals.

## `sources/perfetto/ui/src/base/resize_observer.ts`
Purpose: tiny disposable wrapper around `ResizeObserver`. Important symbols: `SimpleResizeObserver` constructor and `[Symbol.dispose]()` cleanup. Integration role: standardizes observer lifecycle with project disposable patterns. Risk: callback is unthrottled; behavior is entirely browser-driven.

## `sources/perfetto/ui/src/base/resolution.ts`
Purpose: compute time-per-pixel resolution rounded down to a power of two. Important symbols: `calculateResolution()`, validation of positive width/duration, `BigintMath.bitFloor`, and `Result<duration>`. Dependencies/integration: depends on `HighPrecisionTimeSpan` duration and result helpers; likely used by sampling/downsampling logic. Risks/study notes: conversion through `Number(dur)` can lose precision for very large spans before flooring back to `bigint`.

## `sources/perfetto/ui/src/base/result.ts`
Purpose: lightweight Rust/StatusOr-style result container. Important symbols: `ErrorResult`, `OkResult<T>`, `Result<T>`, `errResult`, overloaded `okResult`, and `unwrapResult()`. Integration role: used across utilities like WASM proto conversion and resolution calculation. Risk: `unwrapResult()` throws plain `Error`, so structured error data is flattened to strings.

## `sources/perfetto/ui/src/base/semantic_icons.ts`
Purpose: centralized semantic-to-Material-icon name mapping. Important symbols: `Icons` static fields grouped loosely by UI purpose. Integration role: avoids hardcoding glyph names across UI code. Risks/study notes: this is effectively shared UI vocabulary; comments indicate several names are provisional/replaceable.

## `sources/perfetto/ui/src/base/set_utils.ts`
Purpose: basic set algebra helpers with small fast paths. Important symbols: `union`, `intersect`, `isSetEqual`. Integration role: general-purpose collection utilities. Risks/study notes: `union()`/`intersect()` may return one of the original input sets when the other is empty, so callers must not assume a fresh set.

## `sources/perfetto/ui/src/base/set_utils_unittest.ts`
Purpose: verifies union/intersection/equality semantics on small sets. Important coverage: empty-set fast paths and de-duplication. Study note: tests compare by value, not by returned object identity.

## `sources/perfetto/ui/src/base/shared_disposable.ts`
Purpose: add reference counting to an `AsyncDisposable` so multiple consumers can share one underlying resource. Important symbols: `SharedAsyncDisposable.wrap()`, `clone()`, `get()`, `isDisposed`, and `[Symbol.asyncDispose]()` decrement/final-dispose logic. Dependencies/integration: uses `assertFalse` for misuse detection and fits modern `await using` patterns. Risks/study notes: double-dispose and clone-after-dispose are treated as programmer errors, not no-ops.

## `sources/perfetto/ui/src/base/shared_disposable_unittest.ts`
Purpose: confirms reference counting and misuse checks for shared async disposables. Important coverage: underlying dispose fires only at refcount zero, `isDisposed` visibility, and exceptions on double-dispose/clone-after-dispose. Study note: tests model exact disposal ordering expectations.

## `sources/perfetto/ui/src/base/source_map_utils.ts`
Purpose: synchronous embedded-source-map lookup and stack-frame remapping for bundled JS. Important symbols: `decodeVLQ`, `preprocessSourceMap`, `findOriginalPosition`, `mapStackTraceWithMinifiedSourceMap`, per-bundle cache, and `self.__SOURCEMAPS` registry probing. Dependencies/integration: depends on `ErrorStackEntry` shape from logging and on source-map VLQ/mappings format; intended for better browser/worker error reports. Risks/study notes: only embedded source maps are supported here, filename matching is heuristic (`endsWith`), and invalid VLQ chars are handled leniently.

## `sources/perfetto/ui/src/base/source_map_utils_unittest.ts`
Purpose: covers VLQ decoding and original-position lookup across simple, multiline, multisource, and malformed mapping cases. Important coverage: closest-preceding-segment semantics, negative deltas, empty lines, and absence of sources/names. Study note: comment says this is a “new test file,” which suggests it may be freshly added relative to surrounding code.

## `sources/perfetto/ui/src/base/static_initializers.ts`
Purpose: one-time module-side initialization for libraries that need global configuration before broad use. Important symbols: `initializeImmer()` enabling patches/map-set and `setAutoFreeze(true)`, `initializeProtobuf()` disabling `Long.js` support, and guarded `initialize()`. Dependencies/integration: must be first import in bundle entrypoints; BigTrace entry does this explicitly. Risks/study notes: the guard throws if initialization is attempted twice outside normal module semantics; comments indicate auto-freeze is intentionally enabled despite historical bugs.

## `sources/perfetto/ui/src/base/store.ts`
Purpose: immutable store abstraction with root stores and path-based sub-stores built on Immer. Important symbols: `createStore`, `Store<T>`, `RootStore`, `SubStore`, `edit`, `createSubStore`, `Migrate`, and path helpers from `object_utils`. Dependencies/integration: sub-stores proxy reads/writes through parent stores and use migration functions to tolerate missing/unknown subtrees. Risks/study notes: sub-store writes swallow only `TypeError` from missing parent paths and merely `console.warn`; `state` cache invalidation compares subtree references from parent state, so migration quality affects reference stability.

## `sources/perfetto/ui/src/base/store_unittest.ts`
Purpose: specifies root/sub-store mutation, immutability behavior, missing-path handling, migration, and chained sub-store behavior. Important coverage: batch edits, large edit counts, root-to-substore synchronization, undefined backing state, and write-through failure tolerance. Study note: one skipped test documents a known limitation around preserving unrelated nested references after root-level updates.

## `sources/perfetto/ui/src/base/string_utils.ts`
Purpose: binary/text encoding helpers plus a few SQL/UI string utilities. Important symbols: base64 wrappers over `@protobufjs/base64`, `utf8Encode/Decode`, reversible `binaryEncode/Decode`, `sqliteString`, `sqlNameSafe`, `undoCommonChatAppReplacements`, `cropText`, and `splitLinesNonEmpty`. Dependencies/integration: used by WASM/proto tooling, SQL name generation, and UI text rendering. Risks/study notes: `cropText()` manually avoids splitting surrogate pairs; `binaryEncode/Decode` are for JSON-safe byte transport, not general text.

## `sources/perfetto/ui/src/base/string_utils_unittest.ts`
Purpose: verifies base64, UTF-8, arbitrary-binary encoding, SQL escaping, text cropping, and line splitting. Important coverage: non-ASCII UTF-8 roundtrips, invalid-UTF8-safe binary transport, apostrophe escaping, and emoji-safe truncation. Study note: no direct tests cover `sqlNameSafe` or chat-app replacement normalization.

## `sources/perfetto/ui/src/base/time.ts`
Purpose: foundational time/duration model around bigint nanosecond-like units, plus formatting, spans, and timezone/date helpers. Important symbols: branded `time`, `duration`, `Time`, `Duration`, `Timecode`, `TimeSpan`, `formatDate`, `formatTimezone`, and `timezoneOffsetMap`. Dependencies/integration: relies on `BigintMath`, `Brand`, `assertTrue`; widely usable across trace/time UI code. Risks/study notes: many conversions go through `Number` and are explicitly lossy/slow; `TimeSpan.contains()` is half-open; `currentDateHourAndMinute()` mixes ISO date with local hour/minute extraction.

## `sources/perfetto/ui/src/base/time_scale.ts`
Purpose: map between high-precision time space and horizontal pixel space. Important symbols: `TimeScale`, cached `timePerPx`, `timeToPx`, `hpTimeToPx`, `pxToHpTime`, duration conversions, and span conversion helpers. Dependencies/integration: couples `HighPrecisionTimeSpan`, `HighPrecisionTime`, and `HorizontalBounds`; core for timeline rendering. Risks/study notes: zero/nonpositive pixel width falls back to `timePerPx = 1`, which avoids division errors but is a degraded default.

## `sources/perfetto/ui/src/base/time_scale_unittest.ts`
Purpose: checks bidirectional mapping between pixels, times, durations, and high-precision spans. Important coverage: out-of-range extrapolation, fractional duration per pixel, and span conversions. Study note: tests assume deterministic arithmetic from a simple 100-time-unit over 800-pixel scale.

## `sources/perfetto/ui/src/base/time_unittest.ts`
Purpose: comprehensive regression suite for duration formatting/humanization, timecodes, spans, clamp logic, and timezone/date formatting. Important coverage: mixed-unit duration decomposition, negative timecodes, half-open span semantics, and explicit timezone offsets. Study note: this file is the clearest executable spec for the time module’s display behavior.

## `sources/perfetto/ui/src/base/touchscreen_handler.ts`
Purpose: translate raw touch gestures into higher-level pan, pinch-zoom, and mouse-emulation callbacks/events. Important symbols: `TouchscreenHandler`, gesture `mode`, `PAN_TIMEOUT_MS`, `convertTouchIntoMouseEvents()`, and `withInertia()`. Dependencies/integration: uses disposable/event-binding helpers and dispatches synthetic `MouseEvent`/`WheelEvent` to unify touch with existing mouse-driven UI handlers. Risks/study notes: pinch takes precedence and cannot downgrade, mouse-emulation/pan is timing-sensitive, inertia cancellation handles only the generated animation loop, and gesture comments are effectively part of the state machine spec.

## `sources/perfetto/ui/src/base/utils.ts`
Purpose: assorted low-level type and object helpers. Important symbols: `exists`, `ExactlyOne`, `escapeCSSSelector`, `RequiredField`, `getOrCreate`, `createProxy`, `sleepMs`, `maybeUndefined`, `isNumeric`. Integration role: reused broadly across UI/state code. Risks/study notes: `createProxy()` binds override functions to the `overrides` object and base functions to `target`, which matters if methods rely on `this`.

## `sources/perfetto/ui/src/base/uuid.ts`
Purpose: UUID helpers for general and SQL-safe identifiers plus short random column IDs. Important symbols: re-exported `uuidv4`, `uuidv4Sql()`, `shortUuid()`, and URL/SQL-safe `ALPHABET`. Dependencies/integration: uses external `uuid` package and `sqlNameSafe`. Risks/study notes: `shortUuid()` uses `Math.random()` rather than cryptographic randomness and only provides approximate uniqueness.

## `sources/perfetto/ui/src/base/vertical_line_helper.ts`
Purpose: tiny canvas helper for drawing a vertical marker at a trace time or x-position. Important symbols: `drawVerticalLineAtTime()` and private `drawVerticalLine()`. Dependencies/integration: depends on `TimeScale` for time-to-pixel mapping and mutates/restores `ctx.lineWidth`. Risk: x is floored for alignment, which affects subpixel rendering.

## `sources/perfetto/ui/src/base/virtual_canvas.ts`
Purpose: implement a “floating canvas” over a scroll viewport to simulate very large canvases beyond browser size limits. Important symbols: `VirtualCanvas`, overdraw/tolerance options, cached `canvasRect`/`viewportRect`/`viewportLimits`, layout/resize listeners, and `overlapsCanvas()`. Dependencies/integration: uses `DisposableStack`, `Rect2D`, `ResizeObserver`, DOM scroll/size events; intended for scrollable track-like surfaces. Risks/study notes: repaint responsibility is pushed to listeners after move/resize; DPR changes also trigger resize flow; target element overflow is forcibly hidden.

## `sources/perfetto/ui/src/base/wasd_key_mapping.ts`
Purpose: physical-key-based navigation key mapping enum using `KeyboardEvent.code`. Important symbols: `KeyMapping` values for pan/zoom (`KeyA`, `KeyD`, `KeyW`, `KeyS`). Integration role: documents and centralizes layout-independent hotkey choices. Study note: comments explain why physical key position is preferred over localized character values.

## `sources/perfetto/ui/src/base/zod_utils.ts`
Purpose: introspect a Zod schema into a small discriminated union usable by UI controls. Important symbols: `ZodSchemaInfo`, local `JSONSchema` subset, and `getZodSchemaInfo()` based on `schema.toJSONSchema()`. Dependencies/integration: depends on Zod public API, not internal schema internals. Risks/study notes: only booleans, strings, numbers/integers, and string enums are recognized; everything else intentionally collapses to `unknown`.

## `sources/perfetto/ui/src/base/zod_utils_unittest.ts`
Purpose: verifies supported schema introspection cases and explicit fallbacks to `unknown`. Important coverage: numeric min/max constraints, Zod enums including native string enums, rejection of numeric enums/object/array/record, and integer schemas. Study note: the tests pin the design choice that numeric enums are unsupported.

## `sources/perfetto/ui/src/base/zoned_interaction_handler.ts`
Purpose: declarative interaction manager for canvas-like regions with click, drag, wheel, cursor, and modifier-aware behavior. Important symbols: `Zone`, `DragConfig`, `ZonedInteractionHandler`, sticky `currentGesture`, cursor updates, touch integration via `convertTouchIntoMouseEvents`, and hit-testing with `Rect2D`. Dependencies/integration: uses DOM helpers, geometry types, touch translator, and mutable per-frame `update()` calls from rendering code. Risks/study notes: zone order defines precedence; drag continuity relies on stable `id`; drag start callback exists in types but is never invoked in visible implementation.

## `sources/perfetto/ui/src/base/zoned_interaction_handler_unittest.ts`
Purpose: exercises zone precedence, click/drag behavior, minimum-distance dragging, modifier gating, dynamic zone updates during drag, and cursor changes. Important coverage: sticky drag across zone updates and click-vs-drag distinctions. Study note: wheel handling is skipped due to happy-dom limitations, so that path is less protected in this subset.

## `sources/perfetto/ui/src/bigtrace/bigtrace_app.ts`
Purpose: minimal singleton app container for BigTrace, intentionally avoiding full trace/WASM app state. Important symbols: `BigTraceApp.instance`, `omnibox`, and `commands`. Dependencies/integration: creates `OmniboxManagerImpl` and `CommandManagerImpl` from core modules and is consumed by BigTrace UI components. Risk: singleton lifetime means command/omnibox state is global within the BigTrace frontend.

## `sources/perfetto/ui/src/bigtrace/help_modal.ts`
Purpose: show BigTrace-specific help content and enumerate registered command hotkeys. Important symbols: `toggleHelp()`, `BigTraceHelpContent`, `keycap()`, and use of `HotkeyGlyphs`/`Keycap`. Dependencies/integration: pulls SCSS, Mithril, modal widgets, and `BigTraceApp.instance.commands`; command rows are built dynamically from current registrations. Risks/study notes: static text currently duplicates `Ctrl+Enter` rows for query execution and selection execution.

## `sources/perfetto/ui/src/bigtrace/index.ts`
Purpose: BigTrace frontend entrypoint that initializes globals, assets, CSP, routing, theming, layout, command registration, and mounting. Important symbols: `main()`, `setupContentSecurityPolicy()`, `BigTraceLayout`, `BigTraceRoot`, `registerCommands()`, and bridge globals like `sidebarToggleFn`. Dependencies/integration: imports `static_initializers` first, loads CSS manually, mounts Mithril root, registers global error handlers, hotkeys, routes, and BigTrace-specific commands. Risks/study notes: CSP is injected as a meta tag at runtime; service workers are explicitly unregistered; query page is kept mounted across route changes to preserve grid state.

## `sources/perfetto/ui/src/bigtrace/layout/omnibox.ts`
Purpose: BigTrace omnibox UI and presentational dropdown layer, mirroring the main app’s omnibox with BigTrace-specific behavior. Important symbols: `Omnibox`, mode-specific renderers, recent-command tracking, `OmniboxWidget`, `OmniboxOptionRow`, and `fuzzyFilterCommands()`. Dependencies/integration: heavily tied to `BigTraceApp.instance.omnibox/commands`, Mithril, fuzzy matching, popup/chip/hotkey widgets, and registered omnibox modes. Risks/study notes: search-mode submit is intentionally a no-op in BigTrace; outside-click handling is manually wired; command palette excludes its own opener command to avoid recursive no-op clutter.

## `sources/perfetto/ui/src/bigtrace/layout/sidebar.ts`
Purpose: BigTrace sidebar navigation with collapsible sections and route-aware active items. Important symbols: `SIDEBAR_SECTIONS`, `SidebarMenuItem`, `Sidebar`, `_sectionExpanded`, and use of `setRoute()` for title-home navigation. Dependencies/integration: uses shared sidebar SCSS, asset loading for the logo, `Icon`, `classNames`, and local router/routes. Risks/study notes: expansion state is component-local/in-memory only; item clicks rely on provided `href` plus optional `onclick`.

## `sources/perfetto/ui/src/bigtrace/layout/topbar.ts`
Purpose: thin topbar wrapper that hosts the BigTrace omnibox and adapts styling when the sidebar is hidden. Important symbols: `Topbar` and `sidebarVisible`-driven class toggling. Dependencies/integration: imports shared topbar SCSS and `Omnibox`. Study note: this file is intentionally minimal; most behavior lives in omnibox and surrounding layout.
