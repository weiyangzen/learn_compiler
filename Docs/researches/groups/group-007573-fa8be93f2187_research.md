## `sources/perfetto/ui/src/base/bigint_math_unittest.ts`
- Purpose: behavioral contract for `BigintMath` utilities from `./bigint_math`; this file is the only visible specification for that module here.
- Important coverage: power-of-two helpers (`bitCeil`, `bitFloor`, `log2`), quantization (`quant`, `quantFloor`, `quantCeil`), scalar helpers (`max`, `min`, `abs`, `clamp`), bit counting (`popcount`), and `ratio`.
- Dependencies: Vitest/Jest-style `describe`/`it`/`expect`; imports `BigintMath as BIM`.
- Integration role: defines edge-case expectations for BigInt-heavy UI math, especially around time/size scaling and bucket rounding.
- Risks: `quantRound` suite actually re-tests `BIM.quant`, so a distinct `quantRound` implementation could regress without detection; `ratio` only tests normal divisors, not divide-by-zero.
- Study notes: negative handling is explicit for many APIs; `popcount` must throw on negative values with a specific message.

## `sources/perfetto/ui/src/base/binary_search.ts`
- Purpose: generic binary-search helpers over sorted `ArrayLike<number | bigint>` inputs.
- Important symbols: `search` returns last index `<= needle`; `searchEq` returns exact-match half-open range; `searchRange` returns enclosing half-open range; `searchSegment` returns neighbor indices around a needle.
- Dependencies: no external imports; relies on recursive private helpers `searchImpl` and `searchRangeImpl`.
- Integration role: reusable lookup primitive for sorted trace/timeline arrays and typed arrays.
- Risks: assumes sorted ascending input and homogeneous numeric type; `searchRangeImpl` linearly expands duplicate runs after an equality hit, so worst-case duplicate blocks degrade from logarithmic to linear.
- Study notes: `Range` is typed as `[number, number]` but semantically varies between half-open ranges and neighbor pairs depending on API.

## `sources/perfetto/ui/src/base/binary_search_unittest.ts`
- Purpose: verifies the exact semantics of the four binary-search APIs.
- Important coverage: empty arrays, singletons, insertion edges, duplicate ranges, `Float64Array` support, and `searchSegment` behavior on repeated values.
- Dependencies: imports `search`, `searchEq`, `searchRange`, `searchSegment`.
- Integration role: locks down the nonstandard return semantics, especially half-open range behavior and “last `<= needle`” indexing.
- Risks: no bigint cases despite bigint support in implementation; no explicit optRange tests for `searchEq`/`searchRange`.
- Study notes: for duplicates, `searchSegment([1,2,2,3],2)` returns `[2,3]`, i.e. last equal and next larger, not first equal.

## `sources/perfetto/ui/src/base/brand.ts`
- Purpose: simple TypeScript nominal-typing helper.
- Important symbol: `Brand<T, V extends string> = T & {__type: V}`.
- Dependencies: type-only, no runtime code.
- Integration role: gives otherwise-compatible structural types distinct identities.
- Risks: brand exists only at compile time; unsound casts can bypass it easily.
- Study notes: marker property is `__type`, so any manual object construction matching it can satisfy the type.

## `sources/perfetto/ui/src/base/canvas2d_renderer.ts`
- Purpose: Canvas 2D fallback implementation of the renderer abstraction when WebGL is unavailable.
- Important symbols: `Canvas2DRenderer`, `pushTransform`, `clip`, `drawMarkers`, `drawSlices`, `drawStepArea`, `resetTransform`, `clear`, plus cached `getHatchedPattern`.
- Dependencies: `Color`, `Transform1D/2D`, and renderer-layer types/constants like `RECT_PATTERN_HATCHED`, `RECT_PATTERN_FADE_RIGHT`, `rowTopFromLayout`, `rowHeightFromLayout`.
- Integration role: mirrors the GPU renderer’s row-layout, pattern, transform, and clipping behavior in CPU/canvas space.
- Risks: culling/clamping math divides by `t.scaleX/scaleY`; zero or negative scales would be fragile. Pattern/fade logic resets cached fill color state manually. Uses `document.createElement('canvas')`, so this path is DOM-bound.
- Study notes: clip bounds are stored in physical post-transform coordinates to keep CPU-side culling aligned with active transforms.

## `sources/perfetto/ui/src/base/canvas_utils.ts`
- Purpose: small CanvasRenderingContext2D helpers.
- Important symbols: `drawDoubleHeadedArrow`, overloaded `canvasClip`, and `canvasSave` returning a `Disposable`.
- Dependencies: `Size2D` and `Point2D` types from `geom`.
- Integration role: convenience layer for canvas drawing and RAII-style save/restore with `using`.
- Risks: `canvasClip` mutates the current clip without saving/restoring; caller must manage state. `drawDoubleHeadedArrow` hardcodes arrowhead geometry.
- Study notes: overloads allow either rect-like objects or raw coordinates for clipping.

## `sources/perfetto/ui/src/base/chunked_task.ts`
- Purpose: cooperative task chunking around the browser Scheduler API with fallbacks.
- Important symbols: global `Scheduler` declaration, `postTask`, `yieldTask`, `ChunkedTaskContext`, `deferChunkedTask`, `createChunkedTaskContext`.
- Dependencies: browser globals `scheduler`, `setTimeout`, `performance.now`.
- Integration role: lets long-running UI work periodically yield to avoid blocking frames/input.
- Risks: fallback timing is coarse; `postTask` ignores returned promises/errors from callbacks; budget logic depends on monotonic `performance.now()`.
- Study notes: default work budget is 4 ms; `deferChunkedTask` first moves work into a new task, then exposes `shouldYield()`/`yield()` for cooperative loops.

## `sources/perfetto/ui/src/base/classnames.ts`
- Purpose: fast class string joiner for HTML attributes.
- Important symbol: `classNames(...args)` where args can be `string | false | undefined | null`.
- Dependencies: none.
- Integration role: lightweight alternative to a general-purpose classnames library.
- Risks: intentionally treats empty string as falsy and drops it; optimized string concatenation may be less flexible than array-based logic.
- Study notes: returns `undefined` instead of `''` when nothing survives filtering.

## `sources/perfetto/ui/src/base/classnames_unittest.ts`
- Purpose: validates class name joining semantics, especially common boolean-flag usage.
- Important coverage: ignores empty/falsy inputs, preserves embedded spaces in existing class tokens, and handles possibly undefined values.
- Dependencies: imports `classNames`.
- Integration role: protects a performance-sensitive helper from behavioral drift.
- Risks: no explicit test for all-falsy inputs returning `undefined`.
- Study notes: examples show intended idiom: `foo && 'foo'`.

## `sources/perfetto/ui/src/base/clipboard.ts`
- Purpose: safe wrapper for copying text via the Clipboard API.
- Important symbol: `copyToClipboard(text: string): Promise<void>`.
- Dependencies: `navigator.clipboard.writeText`, `console.error`.
- Integration role: isolates clipboard failures and prevents them from propagating to callers.
- Risks: failures are swallowed after logging; callers cannot distinguish success from failure by return value alone.
- Study notes: browser permission/security-context issues will surface only through console logging here.

## `sources/perfetto/ui/src/base/color.ts`
- Purpose: immutable color library covering HSL/HSLuv representations, RGB/hex conversion, CSS serialization, and packed RGBA generation.
- Important symbols: `Color` interface; abstract `HSLColorBase`; concrete `HSLColor` and `HSLuvColor`; helpers `hslToRgb`, `hexToRgb`, `rgbToHsl`, `colorCompare`.
- Dependencies: external `hsluv` package and local numeric `clamp`.
- Integration role: core UI color manipulation layer; also emits packed `0xRRGGBBAA` values consumed by renderers.
- Risks: packed RGBA uses JS bitwise ops on signed 32-bit numbers, so values may appear negative numerically even though bit patterns are intentional. `hexToRgb` silently returns zeros for malformed lengths. HSLuv path floors channels while HSL path rounds.
- Study notes: immutability is central; derived fields like `cssString`, `rgba`, and `perceivedBrightness` are precomputed in constructors for hot-path use.

## `sources/perfetto/ui/src/base/color_scheme.ts`
- Purpose: interface describing a small semantic UI color palette.
- Important symbols: `ColorScheme` with `base`, `variant`, `disabled`, and matching text colors.
- Dependencies: `Color` type.
- Integration role: contract for components/themes that need coordinated foreground/background colors.
- Risks: purely structural; no enforcement of contrast/accessibility.
- Study notes: comment hints future light/dark expansion but current interface is single-variant.

## `sources/perfetto/ui/src/base/comparison_utils.ts`
- Purpose: comparison and sorting helpers for generic and heterogeneous values.
- Important symbols: `ComparisonFn`, `SortDirection`, `comparingBy`, `withDirection`, `SortableValue`, `compareUniversal`.
- Dependencies: `isString` from `object_utils`.
- Integration role: standardized sorting behavior for table/grid-like UI data.
- Risks: `SortableValue` includes `bigint`, but `compareUniversal` has no bigint-specific same-type branch; bigint falls through to mixed-kind ordering. `columnTypeKind` also treats bigint as the final catch-all bucket with `Uint8Array`.
- Study notes: `compareUniversal` imposes a type ordering: `undefined < null < number < string < Uint8Array/other`.

## `sources/perfetto/ui/src/base/deferred.ts`
- Purpose: promise factory exposing `resolve` and `reject`.
- Important symbols: `Deferred<T>` interface and `defer<T>()`.
- Dependencies: native `Promise`, `Object.assign`.
- Integration role: coordination primitive for async workflows needing external resolution.
- Risks: relies on `any` casts and mutation of a `Promise` object; easy to misuse or leave unresolved.
- Study notes: returned object is both awaitable and imperative.

## `sources/perfetto/ui/src/base/deferred_unittest.ts`
- Purpose: verifies resolve/reject behavior and microtask timing expectations.
- Important coverage: post-`resolve()` callback runs asynchronously, resolution with value, rejection propagation.
- Dependencies: `defer`, `Deferred`.
- Integration role: confirms callers can depend on native promise semantics despite the wrapper.
- Risks: no multiple-resolve/reject tests.
- Study notes: first test specifically proves `then` handlers do not run synchronously.

## `sources/perfetto/ui/src/base/disposable_polyfill.ts`
- Purpose: polyfills `Symbol.dispose` and `Symbol.asyncDispose` for browsers lacking explicit resource management symbols.
- Important symbols: side-effectful assignments to `Symbol.dispose` / `Symbol.asyncDispose`.
- Dependencies: global `Symbol`.
- Integration role: foundational compatibility layer for `using`, `DisposableStack`, and RAII helpers elsewhere in `base`.
- Risks: mutates built-in `Symbol`; uses `@ts-ignore` rather than formal typings.
- Study notes: intentionally minimal; does not polyfill full stack classes, only the well-known symbols.

## `sources/perfetto/ui/src/base/disposable_stack.ts`
- Purpose: local implementations of TC39 `DisposableStack` and `AsyncDisposableStack`.
- Important symbols: `use`, `defer`, `adopt`, `move`, `[Symbol.dispose]`, `[Symbol.asyncDispose]`, `disposed`.
- Dependencies: `Disposable` / `AsyncDisposable` protocol symbols.
- Integration role: standardized cleanup aggregation for DOM listeners, transforms, temporary resources, and async teardown.
- Risks: TODO notes missing error suppression/aggregation behavior from the proposal; `move()` transfers resources but not `isDisposed`; `use()` on `AsyncDisposableStack` silently ignores values lacking dispose methods.
- Study notes: disposal order is LIFO via `.pop()`, matching stack semantics.

## `sources/perfetto/ui/src/base/disposable_unittest.ts`
- Purpose: validates LIFO disposal and bridging of sync disposables into async stack.
- Important coverage: order `[1,2,3]`, async sequencing, and acceptance of plain `Disposable` in `AsyncDisposableStack`.
- Dependencies: `AsyncDisposableStack`, `DisposableStack`.
- Integration role: protects cleanup semantics relied on by many RAII-style helpers.
- Risks: no tests for `move`, `adopt`, or repeated disposal.
- Study notes: third test only checks that sync disposable usage in async stack does not throw.

## `sources/perfetto/ui/src/base/dom_utils.ts`
- Purpose: DOM utility collection for containment, ref lookup, element typing, editability detection, pointer offset math, and disposable event binding.
- Important symbols: `CSSCursor` union, `isOrContains`, `findRef`, `toHTMLElement`, `elementIsEditable`, `currentTargetOffset`, `bindEventListener`.
- Dependencies: `Vector2D` from `geom`.
- Integration role: common DOM plumbing used by interaction and hotkey code.
- Risks: `findRef` interpolates raw `ref` into a CSS selector without escaping; `elementIsEditable` only treats `[contenteditable=true]` as editable, not generic `contenteditable`; `bindEventListener` omits the `options` argument on removal.
- Study notes: `currentTargetOffset` prefers `offsetX/Y` only when target and currentTarget match; otherwise recomputes from bounding rect.

## `sources/perfetto/ui/src/base/dom_utils_unittest.ts`
- Purpose: exercises all major DOM helper behaviors under jsdom.
- Important coverage: containment directionality, `ref` search in self and descendants, HTMLElement narrowing failure on SVG, editable/non-editable inputs, nested textarea case, listener disposal idempotence.
- Dependencies: `vitest` mock types and DOM helpers.
- Integration role: documents expected cross-helper semantics for event/UI code.
- Risks: no `currentTargetOffset` coverage.
- Study notes: repeated disposal of returned listener disposable is expected to be harmless.

## `sources/perfetto/ui/src/base/download_utils.ts`
- Purpose: browser file download helper supporting either File System Access API or anchor/object-URL fallback.
- Important symbols: `download`, `downloadUrl`, internal `createUrl`, `FilePickerOptions`, ambient declarations for `showSaveFilePicker`.
- Dependencies: local `exists`, DOM `Blob/File`, `URL`, `document`, `window`.
- Integration role: centralizes export/save flows and bridges modern picker UX with older download behavior.
- Risks: picker path swallows all errors as “user cancel”; fallback relies on `document.body` and pop-up/download behavior; MIME inference is coarse.
- Study notes: uses `using` with a disposable object URL, so explicit resource management support matters here.

## `sources/perfetto/ui/src/base/errors.ts`
- Purpose: normalizes arbitrary JS error shapes into messages and selectively suppresses known cache errors.
- Important symbols: `getErrorMessage`, `ignoreCacheUnactionableErrors`, internal `ErrorLikeObject`.
- Dependencies: local `exists`.
- Integration role: shared error formatting and cache-error filtering layer.
- Risks: string matching on `'UnknownError'` is broad; object-stringification fallback may hide non-enumerable details.
- Study notes: handles raw strings, `Error.message`, nested `error.message`, and opaque objects.

## `sources/perfetto/ui/src/base/events.ts`
- Purpose: minimal typed event source/listener abstraction with disposable subscriptions.
- Important symbols: `EvtListener`, `Evt`, `EvtSource.addListener`, `EvtSource.notify`.
- Dependencies: `Disposable` protocol only.
- Integration role: internal pub/sub primitive for stateful UI components without heavier reactive infrastructure.
- Risks: listener array is iterated directly, so mutations during notification may affect traversal order; `notify` swallows listener failures via `Promise.allSettled`.
- Study notes: `addListener` disposal removes by `indexOf`, so duplicate listener functions would remove one occurrence at a time.

## `sources/perfetto/ui/src/base/events_unittest.ts`
- Purpose: validates sync/async event delivery and listener disposal.
- Important coverage: void events, argument passing, async listener awaiting with `defer`, `DisposableStack` integration.
- Dependencies: `defer`, `DisposableStack`, `EvtSource`.
- Integration role: confirms `notify()` can be awaited for async listeners while still working synchronously for simple ones.
- Risks: tests call `ev.notify()` without awaiting in sync cases, relying on immediate synchronous invocation before returned promise settles.
- Study notes: after disposing a stack, new listeners can still be added and work.

## `sources/perfetto/ui/src/base/file_utils.ts`
- Purpose: human-readable file size formatting.
- Important symbol: `formatFileSize(bytes: bigint | number): string`.
- Dependencies: none.
- Integration role: presentation helper for downloads/uploads/file inspectors.
- Risks: converts bigint to `Number`, so very large values lose precision; no TB+ units or localization.
- Study notes: thresholds are binary (`1024`) but labels are plain `KB/MB/GB`.

## `sources/perfetto/ui/src/base/fuzzy.ts`
- Purpose: fuzzy search and highlighting utilities over arbitrary item lists.
- Important symbols: `FuzzyFinder`, `computeHighlightSegments`, `fuzzyMatch`, `camelCaseTokenize`, `FuzzySegment`, `FuzzyResult`.
- Dependencies: external `minisearch`.
- Integration role: powers approximate search/filter UX while also providing render-ready highlight spans.
- Risks: highlight logic is independent of MiniSearch ranking/tokenization and can highlight a different match path than the search engine used. `computeHighlightSegments` deduplicates indices but only highlights first substring hit per token.
- Study notes: tokenization splits on punctuation and camel-case boundaries, enabling queries like `memory` for `LiveMemory`.

## `sources/perfetto/ui/src/base/fuzzy_unittest.ts`
- Purpose: defines expected fuzzy search behavior and highlighting examples.
- Important coverage: empty query returns all items in original order, exact/approximate/case-insensitive matches, camelCase tokenization, and `fuzzyMatch` segment output.
- Dependencies: `FuzzyFinder`, `fuzzyMatch`.
- Integration role: guards both search filtering and UI highlighting semantics.
- Risks: no direct tests for `computeHighlightSegments`; ranking order is mostly left loose except empty search.
- Study notes: approximate match tests accept partial segment arrangements, acknowledging non-unique valid highlights.

## `sources/perfetto/ui/src/base/gcs_uploader.ts`
- Purpose: content-addressed upload helper for Google Cloud Storage with dedupe, progress tracking, and abort support.
- Important symbols: `BUCKET_NAME`, MIME constants, `isValidGcsFileName`, `GcsUploader`, `hashFileStreaming`.
- Dependencies: `defer`, `Time`, `sha1`, `digestToHex`, browser `fetch`, `XMLHttpRequest`, `crypto.subtle`, `performance`.
- Integration role: likely used for trace/file sharing flows where uploads should be public and resumable-at-UI-level.
- Risks: `hashFileStreaming` is explicitly not true file SHA-1, only a chunk-digest-of-digests scheme. GCS existence check and upload are public network operations with little retry/error classification. `waitForCompletion` resolves on both success and error; caller must inspect `state`.
- Study notes: `uploadedUrl` is deterministic from bucket and filename; `onProgress` is invoked on progress, error, abort, and load end.

## `sources/perfetto/ui/src/base/generic_set.ts`
- Purpose: set-like container for compound objects via string interning.
- Important symbols: `GenericSet<T>`, `interner`, `backingMap`, `has/add/delete/values`.
- Dependencies: native `Map`.
- Integration role: workaround for structural-object equality limits of native `Set`.
- Risks: correctness depends entirely on the provided interner being injective and stable; no size/clear/iteration protocol beyond `values()`.
- Study notes: stored values are the original `T`, keyed by interned string.

## `sources/perfetto/ui/src/base/geom.ts`
- Purpose: foundational 2D geometry and transform library.
- Important symbols: `Point2D`, `Vector2D`, `Rect2D`, bounds/size interfaces, `Transform1D`, `Transform2D`, `Transform2D.compose`, `Transform2D.toMat3`.
- Dependencies: none.
- Integration role: shared math substrate for DOM hit-testing, canvas layout, and WebGL coordinate transforms.
- Risks: `Rect2D.intersect` on non-overlapping rects is documented as effectively undefined and may yield inverted rectangles. `Transform2D.compose` assumes simple scale+translate composition only.
- Study notes: `Transform2D.toMat3` emits column-major data intended for `uniformMatrix3fv`; comments explicitly define transform semantics.

## `sources/perfetto/ui/src/base/geom_unittest.ts`
- Purpose: exercises vector math, rectangle operations, and transform composition.
- Important coverage: point/size polymorphism, intersection, expansion, translation, containment, factory constructors, boundary semantics for `containsPoint`, and `Transform2D.compose`.
- Dependencies: `Vector2D`, `Rect2D`, `Bounds2D`, `Transform2D`.
- Integration role: locks down geometry behavior relied on by renderer/layout code.
- Risks: intentionally skips non-overlapping intersection behavior.
- Study notes: `containsPoint` is inclusive on left/top and exclusive on right/bottom.

## `sources/perfetto/ui/src/base/gl/chevrons.ts`
- Purpose: WebGL2 instanced renderer for chevron-style markers using signed distance fields.
- Important symbols: `ChevronBatch`, `createChevronTexture`, `createBatchProgram`, shader sources, SDF constants (`SDF_TEX_SIZE`, `SDF_SPREAD`, `SDF_PADDING`), `CHEVRON_VERTICES`.
- Dependencies: local SDF helpers, geom types, renderer types, and WebGL helper functions.
- Integration role: GPU path for marker rendering in the modern renderer, replacing 2D callback-based marker drawing.
- Risks: assumes WebGL2 integer attributes and instancing support; fragment AA formula uses `u_viewScale.y` in denominator for width-based smoothing, which is easy to get wrong under nonuniform scaling. No explicit disposal of GL resources.
- Study notes: marker vertical placement is computed in the vertex shader from `RowLayout`, matching CPU renderer row formulas.

## `sources/perfetto/ui/src/base/gl/gl.ts`
- Purpose: strict WebGL helper wrappers that throw instead of returning nullable/sentinel values.
- Important symbols: `createShader`, `createBuffer`, `createTexture`, `getUniformLocation`, `getAttribLocation`, `compileShader`, `linkProgram`, `createProgram`.
- Dependencies: WebGL2 API only.
- Integration role: shared low-level utility layer for all GL renderer modules.
- Risks: `createProgram` does not delete shaders after linking; error messages are helpful but resource cleanup on failures is partial.
- Study notes: `getUniformLocation` and `getAttribLocation` enforce that shader symbols must survive optimization or code must handle failure earlier.

## `sources/perfetto/ui/src/base/gl/sdf.ts`
- Purpose: CPU generation of polygon signed distance fields plus texture upload helper.
- Important symbols: `generatePolygonSDF`, `createSDFTexture`, private `sdSegment`, `isInsidePolygon`, `sdPolygon`.
- Dependencies: `Point2D`, WebGL2.
- Integration role: enables resolution-independent rendering of marker shapes such as chevrons.
- Risks: O(texture_size^2 * vertex_count) generation cost is acceptable for small static textures but not dynamic large shapes. `createSDFTexture` uses non-null assertion on `gl.createTexture()`.
- Study notes: alpha channel stores the normalized SDF with `0.5` representing the boundary.

## `sources/perfetto/ui/src/base/gl/slices.ts`
- Purpose: WebGL2 instanced slice/rect renderer with pattern support and shader-side clipping.
- Important symbols: `SliceBatch`, `createSliceProgram`, shader uniforms for transforms/clip/row layout, pattern flags from renderer constants.
- Dependencies: geom transform types, renderer `SliceBuffers`/`RowLayout`, GL helpers.
- Integration role: GPU equivalent of `Canvas2DRenderer.drawSlices`, handling large numbers of timeline rectangles efficiently.
- Risks: constructor retrieves attribute locations directly with `gl.getAttribLocation` instead of strict wrapper, so missing attributes return `-1` unchecked. Clamping occurs in shader; incorrect clip/input transforms can silently squash geometry to zero-width.
- Study notes: minimum visible width is enforced in CSS pixels before device-space transform.

## `sources/perfetto/ui/src/base/gl/step_area.ts`
- Purpose: WebGL2 instanced renderer for step-area charts with fill alpha and range indicator strokes.
- Important symbols: `StepAreaBatch`, `createStepAreaProgram`, shader pipeline splitting data transform and DPR transform.
- Dependencies: `Transform2D`, `StepAreaBuffers`, GL helpers.
- Integration role: GPU path for counter/frequency-style tracks rendered as filled step functions.
- Risks: uses `gl.blendEquation(gl.MAX)` temporarily, so state restoration matters; `uploadBuffer` uploads full arrays, not trimmed by `count`, unlike other GL batches. No resource disposal.
- Study notes: each instance renders a full-height quad and lets the fragment shader discard irrelevant pixels, simplifying crisp stroke/fill behavior.

## `sources/perfetto/ui/src/base/gl/webgl_renderer.ts`
- Purpose: top-level WebGL-backed implementation of the shared `Renderer` interface, with paired Canvas2D state for clipping/transforms.
- Important symbols: `WebGLRenderer`, `pushTransform`, `drawMarkers`, `drawSlices`, `drawStepArea`, `clip`, `clear`.
- Dependencies: renderer interfaces/types, `DisposableStack`, `SliceBatch`, `ChevronBatch`, `StepAreaBatch`, `Color`, `Transform1D/2D`.
- Integration role: orchestrates the GPU renderer and keeps Canvas2D in sync for any remaining 2D operations.
- Risks: `drawMarkers` ignores the supplied `MarkerRenderFunc`, so this implementation is effectively specialized to chevrons/buffer-driven markers. `clip()` disables scissor outright on dispose rather than restoring nested prior state.
- Study notes: keeps separate logical transform and clip state in JS; GL scissor uses physical canvas coordinates with Y flip.

## `sources/perfetto/ui/src/base/hash.ts`
- Purpose: string hashing plus SHA-1 helpers.
- Important symbols: `hash`, `sha1`, `digestToHex`.
- Dependencies: `TextEncoder`, `crypto.subtle`.
- Integration role: lightweight bucketing/hash use plus cryptographic digest support for uploads/content-addressing.
- Risks: `hash` is a non-cryptographic 32-bit algorithm and may produce negatives before `Math.abs`; `sha1` accepts `ArrayBuffer` but not typed-array views despite doc wording mentioning ArrayBuffer(View).
- Study notes: `digestToHex` is shared with streaming uploader code.

## `sources/perfetto/ui/src/base/high_precision_time.ts`
- Purpose: immutable mixed bigint-plus-fraction time value for precision beyond JS numbers.
- Important symbols: `HighPrecisionTime`, `RoundMode`, `ZERO`, `toTime`, `toNumber`, arithmetic/comparison helpers, `abs`, `toString`.
- Dependencies: `assertUnreachable`, `Time`, and branded `time` type.
- Integration role: precise timeline/window math where integral trace times must remain exact but fractional zoom math is needed.
- Risks: fractional precision is still IEEE double; `toNumber()` can lose precision for large integrals. `gte()` ignores fractional part when integrals are equal, by design. `abs()` relies on constructor normalization for negative values.
- Study notes: invariant is `0 <= fractional < 1`, enforced by constructor normalization.

## `sources/perfetto/ui/src/base/high_precision_time_span.ts`
- Purpose: immutable span built from `HighPrecisionTime` start plus numeric duration.
- Important symbols: `HighPrecisionTimeSpan`, `ZERO`, factory constructors, `midpoint`, `end`, `translate`, `pad`, `scale`, `intersect`, `fitWithin`, `clampDuration`, containment/overlap checks, `toTimeSpan`.
- Dependencies: `TimeSpan`, `time`, `HighPrecisionTime`.
- Integration role: high-precision viewport/window selection and manipulation.
- Risks: `fromHpTimes` uses `Number(end.sub(start))`, which depends on implicit numeric coercion and looks suspect versus `.toNumber()`. Duration is stored as `number`, so very large or ultra-precise spans can lose precision.
- Study notes: APIs distinguish exact containment from overlap and preserve half-open interval behavior when converted back to `TimeSpan`.

## `sources/perfetto/ui/src/base/high_precision_time_span_unittest.ts`
- Purpose: contract tests for high-precision span construction and window operations.
- Important coverage: integer and HP-time factories, midpoint/end, translation, padding, scaling, intersection, fitWithin, min-duration clamp, equality, containment, overlap, and containment-by-bounds.
- Dependencies: `HighPrecisionTime`, `HighPrecisionTimeSpan`, `Time`.
- Integration role: pins down semantics for window math used in trace navigation.
- Risks: helper `hptime()` duplicates subtle negative-fraction normalization logic; no tests for `toTimeSpan`.
- Study notes: non-overlapping intersections must return `ZERO`.

## `sources/perfetto/ui/src/base/high_precision_time_unittest.ts`
- Purpose: behavioral specification for `HighPrecisionTime`.
- Important coverage: normalization for positive/negative fractional overflow, exact large bigint handling, arithmetic, comparisons, clamping, rounding modes, stringification, absolute value.
- Dependencies: `Time`, `time`, `HighPrecisionTime`.
- Integration role: defines correctness envelope for mixed-precision time arithmetic.
- Risks: duplicate test name `'addTime'` is used for a subtraction case; purely cosmetic but confusing.
- Study notes: helper `mkTime('-0.7')` encodes the normalized negative representation expected by the class.

## `sources/perfetto/ui/src/base/hotkeys.ts`
- Purpose: type-safe hotkey parsing, formatting, and matching with platform-aware `Mod` behavior.
- Important symbols: `Hotkey` template-literal type, `parseHotkey`, `formatHotkey`, `checkHotkey`, `getPlatform`, `hasModKey`, `modKey`.
- Dependencies: `elementIsEditable` from `dom_utils`, browser `window.navigator.platform`.
- Integration role: centralized hotkey policy for the UI, including “disabled in editable fields unless prefixed with `!`”.
- Risks: `Modifier` union appears inconsistent for `'Ctrl+Alt'` / `'Ctrl+Shift+Alt'` because trailing `+` is missing compared with parser regex. Platform detection via `navigator.platform` is brittle. `compareKeys` uses `event.key`, not physical `code`, so layout-dependent.
- Study notes: `shiftExceptions` relaxes shift matching for symbols that usually require shift on US keyboards.

## `sources/perfetto/ui/src/base/hotkeys_unittest.ts`
- Purpose: verifies parsing, matching, editable-field blocking, platform-aware `Mod`, and formatting.
- Important coverage: bare keys, `!` prefix, `Shift`, `Mod` on PC vs Mac, and human-readable output strings.
- Dependencies: `checkHotkey`, `formatHotkey`, `Hotkey`, `parseHotkey`.
- Integration role: protects UI shortcut behavior across platforms.
- Risks: no tests for punctuation/shift-exception keys or `hasModKey`/`modKey`.
- Study notes: editable-field tests use an actual text input to exercise `elementIsEditable`.

## `sources/perfetto/ui/src/base/http_utils.ts`
- Purpose: fetch helpers for timeouts, progress-tracked blob downloads, and serving-root detection.
- Important symbols: `fetchWithTimeout`, `fetchWithProgress`, `getServingRoot`.
- Dependencies: `fetch`, `XMLHttpRequest`, DOM `document.currentScript`, `globalThis`.
- Integration role: network utility layer for asset/data loading and download UX.
- Risks: `fetchWithTimeout` rejects without aborting the underlying fetch; request keeps running. `fetchWithProgress` is XHR-only and blob-only. `getServingRoot` depends on bootstrap/global-script context.
- Study notes: dev mode can override asset root via `__GLOBAL_ASSET_ROOT__`.

## `sources/perfetto/ui/src/base/json_utils.ts`
- Purpose: JSON stringify/parse helpers with bigint-aware behavior.
- Important symbols: `stringifyJsonWithBigints`, `parseJsonWithBigints`, internal `parseJson`.
- Dependencies: native JSON APIs only.
- Integration role: serializing trace/debug objects containing BigInts without crashing `JSON.stringify`.
- Risks: stringify encodes bigints as strings, so round-trip type fidelity is not preserved unless custom parsing is used. `parseJsonWithBigints` depends on the nonstandard reviver `context.source` capability, while the comment notes TS typings lag it.
- Study notes: parser attempts `BigInt(context.source)` for every numeric token, preserving integer lexemes like large literals but falling back for floats.

## `sources/perfetto/ui/src/base/json_utils_unittest.ts`
- Purpose: minimal verification of bigint-safe JSON stringification.
- Important coverage: bigint field becomes a quoted string.
- Dependencies: `stringifyJsonWithBigints`.
- Integration role: protects the core serialization promise of the helper.
- Risks: no tests for pretty-print spacing or `parseJsonWithBigints`.
- Study notes: expected output is compact JSON.

## `sources/perfetto/ui/src/base/keyboard_layout_map.ts`
- Purpose: thin wrapper around the browser Keyboard API’s layout map.
- Important symbols: `KeyboardLayoutMap`, `NotSupportedError`, `nativeKeyboardLayoutMap`.
- Dependencies: `window.navigator.keyboard`.
- Integration role: enables layout-aware key glyph lookup when supported.
- Risks: wrapper depends on insecure-context/browser support quirks and uses relaxed typing for missing DOM definitions.
- Study notes: explicitly throws `NotSupportedError` rather than leaking browser-specific failures for unsupported environments.

## `sources/perfetto/ui/src/base/logging.ts`
- Purpose: normalize runtime errors into structured reports and fan them out to registered handlers.
- Important symbols: `ErrorType`, `ErrorStackEntry`, `ErrorDetails`, `addErrorHandler`, `reportError`.
- Dependencies: generated `VERSION`, local `exists`, browser `location`, `ErrorEvent`, `PromiseRejectionEvent`.
- Integration role: bridge between browser exceptions/rejections and UI/analytics error reporting.
- Risks: stack parsing is heuristic across browser formats; handler failures are not isolated. Uses global mutable handler list without removal API.
- Study notes: strips base URL and version prefix from stack locations to reduce noise; special-cases wasm `RuntimeError` titles using `perfetto::` symbols when available.

## `sources/perfetto/ui/src/base/math_utils.ts`
- Purpose: tiny numeric helper module.
- Important symbols: `clamp`, `floatEqual`, internal `FLOAT_EPSILON = 1e-9`.
- Dependencies: none.
- Integration role: shared low-level math building block, reused by color and likely many other modules.
- Risks: `floatEqual` uses absolute epsilon only, not relative tolerance.
- Study notes: `clamp` is inclusive on both bounds.

## `sources/perfetto/ui/src/base/mithril_utils.ts`
- Purpose: Mithril-specific utility layer spanning vnode inspection, visibility gating, lightweight context, and pointer-drag gesture handling.
- Important symbols: `hasChildren`, `childrenValid`, `Passthrough`, `Gate`, `GateDetector`, `MithrilEvent`, `isEmptyVnodes`, `createContext`, `startDragGesture`.
- Dependencies: `mithril`, `assertIsInstance`, DOM `MutationObserver`, pointer events.
- Integration role: shared view/component primitives and interaction patterns for the Perfetto UI.
- Risks: `createContext` uses a mutable module-local `currentContext`; correctness depends on Mithril rendering order and the reset sentinel vnode. `Gate` caches previous children and intentionally suppresses rerenders, which can surprise components. `startDragGesture` forces `m.redraw()` on pointer move/up.
- Study notes: `GateDetector` watches ancestor `data-gate-open` rather than component instances; `startDragGesture` supports per-gesture handler capture via `onDragStart`.

## `sources/perfetto/ui/src/base/mithril_utils_unittest.ts`
- Purpose: validates drag gesture state machine and custom Mithril context behavior.
- Important coverage: deadzone failure vs drag start, top-level vs per-gesture handlers, teardown after gesture end, `pointercancel`, default/undefined context values, nested/parallel providers, null/complex values.
- Dependencies: `mithril`, `createContext`, `startDragGesture`, jsdom-based helper shims.
- Integration role: protects two subtle utility subsystems that rely heavily on framework/runtime details.
- Risks: tests stub pointer-capture methods because jsdom lacks them; real-browser differences may still exist.
- Study notes: zero-deadzone gestures start immediately on `pointerdown`, so a click becomes a drag end, not a drag failure.

## `sources/perfetto/ui/src/base/monitor.ts`
- Purpose: change detector over a fixed set of reducers producing immutable values.
- Important symbol: `Monitor.ifStateChanged(callback?)`.
- Dependencies: none.
- Integration role: cheap memoization/change-trigger helper for UI state observation.
- Risks: comparison is strict reference/primitive inequality only; mutable objects that change in place will not trigger.
- Study notes: first invocation usually reports change because cached values start as `undefined`.

## `sources/perfetto/ui/src/base/monitor_unittest.ts`
- Purpose: verifies callback firing only on detected state transitions.
- Important coverage: initial change detection, stable-state suppression, changed reducer output retriggering.
- Dependencies: `Monitor`.
- Integration role: confirms the helper’s intended immutable-state usage pattern.
- Risks: only single-reducer case is tested.
- Study notes: test implicitly documents the “first call counts as changed” behavior.
