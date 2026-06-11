## `sources/perfetto/ui/pnpm-lock.yaml`
- Purpose: pnpm v6 lockfile that pins the full UI dependency graph for reproducible installs and builds.
- Important configuration: top-level runtime deps center on Mithril, CodeMirror 6, protobufjs, esbuild, ECharts, zod, pako, and UUID; dev toolchain centers on Rollup 4, Vite 6, Vitest 4, Playwright/Puppeteer, ESLint 9, Sass, and TypeScript 5.5.2.
- Dependencies/integration: multiple packages bring platform-specific optional binaries (`@esbuild/*`, `@rollup/rollup-*`), so install behavior depends on OS/CPU; toolchain packages require modern Node, with many dev packages requiring Node 18+ and Vitest/Happy DOM pushing toward Node 20+.
- Risks/study notes: there are deliberate multi-version splits (`esbuild` 0.21 runtime vs 0.25 dev, `zod` 4 direct vs zod 3 transitively via Chromium BiDi, two `devtools-protocol` versions). That is normal but worth tracking for bundle size, API drift, and debugging dependency-origin issues.

## `sources/perfetto/ui/release/build_channel.py`
- Purpose: builds one UI release channel and deploys it to `gs://ui.perfetto.dev`, with special handling for shared root HTML and versioned `/v<version>/` artifacts.
- Important symbols/config: `BUCKET_NAME`, `INDEX_CHANNELS`, `CHANNELS`, `CAS_MAX_RETRIES`, `CACHE_NO_CACHE`, `VERSION_ATTR_RE`, `GENERATION_RE`; key flows are `build()`, `upload_versioned_dir()`, `cas_write_html()`, `make_stable_updater()`, and `upload_loose_files()`.
- Dependencies/integration: shells out to `git`, `curl`, `gsutil`, `tools/write_version_header.py`, `tools/install-build-deps --ui`, and `ui/build`; designed for Cloud Build and GCS object-generation CAS semantics.
- Risks/study notes: root HTML mutation depends on a regex finding `data-perfetto_version='...'`, so HTML format changes can break deploys; only `stable` updates loose non-HTML files and seeds body HTML, while `canary`/`autopush` only patch version-map entries; `release` intentionally never touches shared root state.

## `sources/perfetto/ui/src/assets/bigtrace.html`
- Purpose: bootstrap shell for Bigtrace UI, providing an early loading spinner, failure screen, cache-clearing helper, and dynamic bundle selection.
- Important symbols/config: `<body data-perfetto_version='{"filled_by_build_js":"."}'>` is the deployment hook; `TIMEOUT_MS = 60000`; script chooses `localStorage.perfettoUiChannel || 'stable'`, resolves a version from the JSON map, then loads `version + '/bigtrace/bigtrace_bundle.js'`.
- Dependencies/integration: body is expected to be fully replaced by `bigtrace/index.ts`; deploy tooling patches the `data-perfetto_version` attribute; uses browser storage APIs, Cache Storage, and Service Worker registration APIs.
- Risks/study notes: if the version attribute is malformed, `JSON.parse` will fail before the app loads; the error UI assumes DOM nodes survive until bootstrap replaces the body; pinned-version fallback is `'.'`, which intentionally loads assets from the current directory.

## `sources/perfetto/ui/src/assets/bigtrace.scss`
- Purpose: BigTrace-specific styling layer on top of shared theme/common assets, covering settings, layout, editor tabs, history, results, and stdlib-table UI.
- Important symbols/config: imports `typefaces` and `common`; uses a dedicated `.pf-bt-` prefix to avoid collisions; many classes encode layout invariants such as `height: 100%`, `min-height: 0`, and `display: contents` for route persistence.
- Dependencies/integration: tightly coupled to shared component class names like `.pf-tabs`, `.pf-split-panel`, `.pf-data-grid`, `.pf-checkbox`, and `.pf-query-history__item`; expects CSS custom properties from shared theme tokens.
- Risks/study notes: relies on modern selectors/features including `:has()` and `@container`; several comments document fragile layout chains where breaking one ancestor height/min-height rule would collapse editors or grids.

## `sources/perfetto/ui/src/assets/common.scss`
- Purpose: shared global CSS baseline for the UI, defining root font/size variables and app-wide resets.
- Important symbols/config: imports `theme`; defines legacy sizing vars plus core font tokens like `--pf-font`, `--pf-font-compact`, `--pf-font-monospace`, and font sizes `xs` through `xxl`.
- Dependencies/integration: establishes global behavior for `html`, `body`, `body > main`, `pre`, `code`, headings, tables, buttons, and drag-overlay behavior via `body.filedrag::after`.
- Risks/study notes: `overflow: hidden` and `overscroll-behavior: contain` are global and can affect scrolling assumptions across the app; coarse-pointer mode disables text selection at the `html` level, which is useful for tablet gestures but broad.

## `sources/perfetto/ui/src/assets/data_explorer/base-page.json`
- Purpose: serialized default Data Explorer graph: slices filtered by a dynamic time range, then aggregated.
- Important symbols/config: node types are `simple_slices`, `time_range_source`, `filter_during`, and `aggregation`; aggregation groups by `process_name` and `thread_name`, with `COUNT(*)`, `COUNT_DISTINCT(name)`, and `SUM(dur)`.
- Dependencies/integration: schema depends on the Data Explorer runtime understanding `nodes`, `rootNodeIds`, and `nodeLayouts`, plus per-node `state` payloads.
- Risks/study notes: there is no explicit schema/version marker in the JSON, so compatibility depends on runtime stability; layout metadata only covers a subset of nodes, implying some placement may be computed or defaulted elsewhere.

## `sources/perfetto/ui/src/assets/data_explorer/examples/joins_learning.json`
- Purpose: tutorial/example graph showing two join patterns: guided “Add column” enrichment and an explicit `join` node with aggregation/sort/limit pre-processing.
- Important symbols/config: Example 1 enriches `simple_slices` with `thread.is_main_thread` via `add_columns`; Example 2 filters `thread_state` to `Running`, aggregates `SUM(dur)` by `utid`, sorts descending, limits to 10, then inner-joins with slices on `utid`.
- Dependencies/integration: relies on node types `table`, `filter`, `aggregation`, `sort`, `limit_and_offset`, `join`, and `add_columns`; includes `labels` for in-UI instructional text and `selectedNodeId` for initial focus.
- Risks/study notes: the JSON stores rich column metadata inline (`type`, aliases, checked flags), so UI/schema drift can invalidate examples; `rootNodeIds` includes both source and derived nodes, which suggests the renderer may allow multiple visible roots rather than only true sources.

## `sources/perfetto/ui/src/assets/data_explorer/examples/learning.json`
- Purpose: general learning/demo graph for Data Explorer interactions such as docking, filtering, branching, interval operations, and multi-child outputs.
- Important symbols/config: examples include `aggregation`, `filter`, `interval_intersect`, and multiple child branches from a single source; instructional `labels` explain UI affordances like docking and filter creation from table interactions.
- Dependencies/integration: depends on the editor/runtime honoring `nodeLayouts` and label overlay metadata; uses multiple disconnected subgraphs to teach different concepts in one asset.
- Risks/study notes: some node layout entries reference IDs not present in `nodes`, which implies stale editor state or tolerated extra metadata; absence of explicit schema version again makes migrations a potential pain point.

## `sources/perfetto/ui/src/assets/data_explorer/examples/slices_example.json`
- Purpose: concrete example workflow combining process-name filtering on slices with a running-thread-state time filter, then aggregating by process.
- Important symbols/config: uses `filterOperator: "OR"` to match three process names, `filter_during` to intersect with `thread_state` rows where `state = "Running"`, and aggregation with `COUNT(*)` plus `SUM(dur)`.
- Dependencies/integration: exercises `simple_slices`, `table`, `filter`, `filter_during`, and `aggregation` nodes; `selectedNodeId` indicates the result node should be focused when loaded.
- Risks/study notes: process names and `track/thread_state` semantics are data-dependent, so this is a usage example rather than a stable test fixture; `partitionColumns` is omitted in `filter_during`, so semantics rely on default runtime behavior.

## `sources/perfetto/ui/src/assets/data_explorer/examples/time_learning.json`
- Purpose: tutorial asset focused on time-based composition, contrasting `filter_during` with `interval_intersect`.
- Important symbols/config: one path finds slices on `track_id = 7` during intervals where `thread_state.cpu = 2`; another path uses `interval_intersect` between filtered `thread_state` and `simple_slices`, partitioned by `utid`.
- Dependencies/integration: uses explanatory `labels` to teach node intent; relies on node types `filter_during` and `interval_intersect` having distinct semantics for temporal filtering vs temporal joining.
- Risks/study notes: tutorial language implies semantic differences that are encoded only indirectly in the node graph, so this file is useful as behavioral documentation; root nodes include both standalone examples.

## `sources/perfetto/ui/src/assets/index.html`
- Purpose: bootstrap shell for the main Perfetto UI, analogous to `bigtrace.html` but with longer timeout and asset preloading.
- Important symbols/config: `TIMEOUT_MS = 120000`; reads `data-perfetto_version`, uses `perfettoUiChannel` from localStorage, preloads `frontend.css`, `MaterialSymbolsOutlined.woff2`, and `Roboto.woff2`, then loads `version + '/frontend_bundle.js'`.
- Dependencies/integration: body is replaced by `frontend/index.ts`; build/deploy tooling rewrites the version map; preload paths assume the versioned serving root layout.
- Risks/study notes: preloads are hardcoded and only cover a small asset subset, so bundle/layout renames must be kept in sync manually; malformed version-map JSON or storage access failures can break bootstrap before the app starts.

## `sources/perfetto/ui/src/assets/perfetto.scss`
- Purpose: top-level stylesheet entrypoint for the main Perfetto UI bundle.
- Important symbols/config: imports `typefaces`, `common`, `details`, and `perf_monitor` in a fixed order.
- Dependencies/integration: acts as a composition file rather than defining styles directly; import order determines cascade and variable/mixin availability.
- Risks/study notes: because this file is pure side-effect imports, accidental reorder/removal can cause subtle global-style regressions without obvious local diffs.

## `sources/perfetto/ui/src/assets/theme.scss`
- Purpose: shared Sass token/mixin library for theme-adjacent concerns such as radii, shadows, transitions, focus rings, and interactive surface colors.
- Important symbols/config: `$border-radius`, `$border-radius-large`, `$anim-timing`, `$box-shadow-*`; mixins `focus`, `transition`, `material-icon`; functions `color-hover-surface`, `color-active-surface`, plus deprecated `color_hover`/`color_active`.
- Dependencies/integration: imports `typefaces`; expects runtime CSS custom properties like `--pf-color-accent` and `--pf-color-interactive-base` to be defined elsewhere.
- Risks/study notes: `color-mix()` is a modern CSS feature, so browser support policy matters; deprecated helpers remain as compatibility shims and are likely still referenced in older styles.

## `sources/perfetto/ui/src/assets/typefaces.scss`
- Purpose: declares bundled webfonts and icon-font mixins used throughout the UI.
- Important symbols/config: `@font-face` blocks for `Roboto`, `Roboto Condensed`, `Roboto Mono`, and `Material Symbols Sharp`; mixins `icon`, `icon-filled`, and `hidden-while-fonts-loading`.
- Dependencies/integration: asset URLs are relative (`assets/*.woff2`) and therefore depend on bundler/serving-root rewriting; `body.pf-fonts-loading` controls temporary icon visibility suppression.
- Risks/study notes: `Roboto Condensed` points at `Roboto.woff2`, so the condensed face is simulated via `font-stretch` rather than a distinct file; `font-display: block` for material symbols may intentionally hide icons until font load completes.

## `sources/perfetto/ui/src/base/array_buffer_builder.ts`
- Purpose: token-based builder for assembling binary payloads into a contiguous `ArrayBuffer`.
- Important symbols/config: `ArrayBufferToken = string | number | Uint8Array`; helpers `tokenLength()` and `insertToken()`; `ArrayBufferBuilder.append()` collects tokens and `toArrayBuffer()` materializes the buffer.
- Dependencies/integration: uses `@protobufjs/utf8` for UTF-8 sizing/writing, `assertTrue` for invariants, and `isString` from `object_utils`; numbers are encoded as 32-bit little-endian unsigned integers.
- Risks/study notes: the docstring says strings are ASCII, but the implementation actually supports UTF-8; numeric tokens are limited to `0..0xffffffff`, so signed/64-bit values need separate handling.

## `sources/perfetto/ui/src/base/array_utils.ts`
- Purpose: grab-bag of small array helpers for equality, filtering, reordering, numeric extrema, and UI composition.
- Important symbols/config: notable exports are `range`, `allUnique`, `arrayEquals`, `isArrayOf`, `removeFalsyValues`, `moveArrayItem`, `valueIfAllEqual`, `intersperse`, `min`, and `max`.
- Dependencies/integration: standalone utilities with no imports; generic signatures are written to support type narrowing (`isArrayOf`) and flexible `ArrayLike` comparisons.
- Risks/study notes: `removeFalsyValues` intentionally drops `0`, `''`, and `NaN`, not just `null`/`undefined`; `moveArrayItem` mutates in place and does no bounds validation; `min`/`max` explicitly propagate `NaN`.

## `sources/perfetto/ui/src/base/array_utils_unittest.ts`
- Purpose: unit coverage for the main array utility behaviors.
- Important symbols/config: tests cover `range`, `allUnique`, `arrayEquals`, `removeFalsyValues`, `moveArrayItem`, `min`, and `max`.
- Dependencies/integration: relies on the project test runner exposing `describe`, `it`, `test`, and `expect`; verifies both happy paths and some edge cases like empty arrays, `NaN`, and infinities.
- Risks/study notes: there is no coverage for `isArrayOf`, `valueIfAllEqual`, or `intersperse`; `moveArrayItem` bounds/error behavior is also untested.

## `sources/perfetto/ui/src/base/assert.ts`
- Purpose: runtime assertion helpers that also improve TypeScript type narrowing.
- Important symbols/config: `assertExists`, `assertDefined`, `assertIsInstance`, `assertTrue`, `assertFalse`, and `assertUnreachable`.
- Dependencies/integration: zero imports; designed as foundational utilities for fail-fast validation and exhaustive union handling across the codebase.
- Risks/study notes: errors are intentionally generic unless callers pass messages; `assertDefined` treats `null` differently from `undefined`, which is called out as useful for SQL-null-heavy code paths.

## `sources/perfetto/ui/src/base/assets.ts`
- Purpose: centralizes asset URL generation relative to the UI serving root.
- Important symbols/config: module-global `rootUrl`, `initAssets()`, and `assetSrc(relPath)`.
- Dependencies/integration: depends on `getServingRoot()` from `http_utils`; comments say `initAssets()` must run once during bootstrap in direct script context.
- Risks/study notes: if `initAssets()` is skipped, `assetSrc()` falls back to raw relative paths because `rootUrl` stays `''`; path concatenation assumes callers pass correctly formed relative paths.

## `sources/perfetto/ui/src/base/async_guard.ts`
- Purpose: ensures a given async operation cannot overlap with itself; concurrent callers share one in-flight promise.
- Important symbols/config: `AsyncGuard<T>` with a single `pendingPromise` field and a `run(func)` method that memoizes only while work is active.
- Dependencies/integration: no imports; used as a concurrency primitive by higher-level helpers like `AsyncLazy`.
- Risks/study notes: `func` is assumed to return a promise; if it throws synchronously before returning one, the guard does not wrap that failure explicitly. Rejections are not cached because `pendingPromise` is cleared in `finally()`.

## `sources/perfetto/ui/src/base/async_guard_unittest.ts`
- Purpose: verifies that concurrent `AsyncGuard.run()` calls collapse onto one execution and that the guard resets after completion.
- Important symbols/config: uses a `defer<void>()` barrier and a shared `counter` so each batch of three calls should all resolve to the same incremented value.
- Dependencies/integration: depends on `deferred` helper and the test framework.
- Risks/study notes: only the shared-success path is tested; there is no explicit coverage for rejection or synchronous throw behavior.

## `sources/perfetto/ui/src/base/async_lazy.ts`
- Purpose: lazy async initializer with success caching and explicit reset semantics.
- Important symbols/config: internal `_value?: T`, `guard = new AsyncGuard<Result<T>>()`, `getOrCreate(factory)`, `value` getter, and `reset()`.
- Dependencies/integration: built on `AsyncGuard`; uses `Result<T>` plus `okResult()` from `result` so failures can be returned without poisoning the cache.
- Risks/study notes: only successful `Result.ok` values are cached; factories returning failures are retried on the next call. As written, `undefined` cannot be distinguished from “not initialized yet,” so caching `T = undefined` is not supported.

## `sources/perfetto/ui/src/base/async_lazy_unittest.ts`
- Purpose: tests failure non-caching, concurrent first-wins behavior, value exposure, and reset for `AsyncLazy`.
- Important symbols/config: `slowFactory()` returns `Result<number>` after a deferred tick; test asserts NaN/Infinity failures do not persist, while concurrent factories all resolve to the first successful value.
- Dependencies/integration: depends on `deferred` plus `errResult`, `okResult`, and `Result`.
- Risks/study notes: behavior when the factory rejects instead of returning `errResult(...)` is not covered here; the test intentionally demonstrates that later concurrent factories are ignored once one call is in flight.

## `sources/perfetto/ui/src/base/async_limiter.ts`
- Purpose: serial async task runner with a max-depth-1 “latest wins” queue.
- Important symbols/config: `Task` pairs a `Deferred<void>` with `work`; `schedule()` enqueues and starts processing; `runTaskQueue()` resolves skipped tasks immediately whenever newer work supersedes them.
- Dependencies/integration: depends on `Deferred`/`defer` from `deferred`; suitable for UI refresh/backpressure cases where intermediate work can be dropped.
- Risks/study notes: skipped tasks resolve successfully, so callers cannot distinguish “executed” from “discarded” by return value alone; the queue stores only closures and deferreds, with no cancellation tokens or result payloads.

## `sources/perfetto/ui/src/base/async_limiter_unittest.ts`
- Purpose: covers execution ordering, overwrite behavior, error propagation, and recovery for `AsyncLimiter`.
- Important symbols/config: tests named `no concurrent callbacks`, `queueing`, `multiple queuing`, `error in callback bubbles up to caller`, and `chain continues even when one callback fails`.
- Dependencies/integration: uses `vi.fn()` mocks, so the project test environment is Vitest-compatible.
- Risks/study notes: concurrency assertions are lightweight because mocked callbacks are synchronous; still, the suite documents the intended “drop intermediate queued task” contract clearly.

## `sources/perfetto/ui/src/base/bezier_arrow.ts`
- Purpose: canvas utility for rendering curved arrows with configurable arrowheads and auto-orientation.
- Important symbols/config: types `CardinalDirection`, `ArrowHeadOrientation`, `ArrowHeadShape`, `ArrowHeadStyle`; core API `drawBezierArrow()` plus helpers `getOri()`, `drawArrowEnd()`, `orientationToAngle()`, `orientationToUnitVector()`, `drawTriangle()`, and `drawCircle()`.
- Dependencies/integration: depends on `Point2D`/`Vector2D` from `geom`, `assertUnreachable`, and the browser canvas API; likely intended for diagram-like UI such as graph/node editors.
- Risks/study notes: auto-orientation uses endpoint deltas rather than actual bezier tangents; circle arrowheads do not retreat the line, so the stroke reaches the center of the circle rather than stopping short.

## `sources/perfetto/ui/src/base/bigint_math.ts`
- Purpose: bigint-oriented math helper class for powers of two, quantization, extrema, popcount, ratios, and clamping.
- Important symbols/config: static constants `INT64_MAX` and `INT64_MIN`; utilities `bitCeil`, `bitFloor`, `log2`, `quant`, `quantFloor`, `quantCeil`, `max`, `min`, `popcount`, `ratio`, `abs`, and `clamp`.
- Dependencies/integration: no imports; this is a pure computation helper for code that cannot safely stay in `number` space.
- Risks/study notes: `ratio()` converts bigints to JS `Number`, so it can lose precision for large values; `popcount()` rejects negatives; `bitFloor()` and `bitCeil()` treat non-positive inputs specially, while `log2()` has no explicit non-positive guard and will return `0` for such inputs via loop behavior.
