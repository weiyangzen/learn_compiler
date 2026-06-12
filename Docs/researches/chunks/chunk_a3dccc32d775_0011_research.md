# Chunk Research: chunk_a3dccc32d775_0011

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 100890-110511

## Overview

This chunk is a preprocessed span of Mozilla/SpiderMonkey C++ headers embedded in `stylo.hpp`. It begins inside `jsapi.h`, moves through principal/security and origin-attribute interfaces, then into style-system, graphics-matrix, layout, selection, arena-allocation, image-loading, frame-state, unit-scale, and pixman declarations. Most content is public API surface and inline helper logic rather than standalone implementations.

## APIs and Types

### SpiderMonkey JS API

- Object/property/array APIs: `JS_DefineConstIntegers`, `JS_DefineProperties`, `JS_AlreadyHasOwnProperty*`, `JS_NewArrayObject`, `JS_IsArrayObject`, `JS_GetArrayLength`, `JS_SetArrayLength`, plus `JS::IsMapObject` and `JS::IsSetObject`.
- ArrayBuffer APIs: creation with owned, external, or mapped contents; stealing/externalizing contents; mapped buffer creation and release.
- Slot/function APIs: `JS_GetReservedSlot`, `JS_SetReservedSlot`, `JS_NewFunction`, `JS::GetSelfHostedFunction`, `JS::NewFunctionFromSpec`, function metadata accessors, function definition helpers, bound-function queries, and `JS::CloneFunctionObject`.
- Script compilation/execution APIs: legacy `JS_Compile*`, `JS::Compile*`, non-syntactic-scope compilation, off-thread compile/decode/finish/cancel, function compilation, `JS_ExecuteScript`, `JS::Evaluate`, module compilation/instantiation/evaluation, module host-defined fields, and module resolve hook setters.
- Compile option classes: `JS::TransitiveCompileOptions`, `JS::ReadOnlyCompileOptions`, `JS::OwningCompileOptions`, and `JS::CompileOptions`.
- Interrupt/promise/async APIs: interrupt callbacks, incumbent-global callback, promise job/rejection callbacks, promise creation/state/result/site inspection, promise resolve/reject/then/reaction helpers, `JS::AsyncTask`, async task callbacks, and `AutoSetAsyncStackForNewCalls`.
- String/symbol/JSON/locale/error APIs: JS string allocation, atomization, flattening, encoding/decoding, `JSAutoByteString`, addon IDs, symbols and well-known symbols, JSON parse/stringify, locale callbacks, error/warning reporting, `JSErrorBase`, `JSErrorNotes`, and `JSErrorReport`.
- Collection/date/regexp/exception APIs: weak map, map, set, date, regexp, pending exception helpers, `JS::AutoSaveExceptionState`, exception stack access, stop-iteration helpers, wrong-thread abort, GC/JIT option APIs, identifier conversion, script caller hiding, transcoding, asm.js cache hooks, wasm module serialization/deserialization, `JS::ForOfIterator`, OOM callbacks, stack capture/saved-frame access, and performance monitoring callbacks.

### XPCOM, Principals, Origin Attributes, and Security

- `nsISerializable`, `nsIPrincipal`, `nsIExpandedPrincipal`, and `nsJSPrincipals` define serializable security principal interfaces, JS principal bridge helpers, refcounting, structured-clone hooks, and script-location APIs.
- WebIDL-style dictionary structs appear for `CompileScriptOptionsDictionary`, `OriginAttributesDictionary`, `OriginAttributesPatternDictionary`, `Base64URLDecodeOptions`, `Base64URLEncodeOptions`, and `HeapSnapshotBoundaries`, with `Init`, JSON/object conversion, tracing, assignment, and atom-cache initialization declarations.
- `ThreadSafeChromeUtils` and `ChromeUtils` expose heap snapshot, weak map/set key inspection, base64url encode/decode, origin-attribute suffix/pattern/equality helpers, origin parsing, and script compilation.
- `nsIScriptSecurityManager` declares wrapper/service/instance checks, URI load checks, principal creation, channel principal derivation, same-origin checks, domain policy activation, and policy script checks.
- `mozilla::OriginAttributes` and `OriginAttributesPattern` extend the generated dictionaries with suffix/origin parsing, first-party-domain stripping, private browsing synchronization, equality, match, and overlap logic.
- `mozilla::BasePrincipal` implements the common principal base class, with final XPCOM principal methods, CSP storage, origin atom storage, origin attributes, principal kind, document-domain state, and inline fast equality/subsumption helpers.
- Network/load interfaces include `nsILoadInfo`, `nsIChannel`, `nsIHttpChannel`, and `mozilla::net::ReferrerPolicy`, covering security flags, principals, sandboxing, tainting, CORS/preflight state, redirects, channel metadata, HTTP headers, response metadata, referrer policies, and string-to-policy parsers.

### Style, CSS, Graphics, Layout, and Presentation

- `mozilla::StyleSheet` is the common Gecko/Servo stylesheet base, implementing DOM CSS stylesheet and CSS loader observer interfaces, ownership/document association, media/title/URI/principal state, rule access/mutation, dirtying hooks, cycle collection, child sheet management, and Gecko/Servo downcast helpers.
- CSS pseudo-element APIs define `CSSPseudoElementType`, pseudo-element atom statics, pseudo-element flags, enabled-state tests, and lookup helpers.
- `mozilla::StyleSetHandle` is a tagged pointer wrapper over `nsStyleSet*` and `ServoStyleSet*`, with many inline forwarding declarations for style resolution, stylesheet mutation, root context notification, and font-face collection.
- Graphics math types include `TriangleTyped`, `TexturedTriangleTyped`, `Quaternion`, `Matrix`, `Matrix4x4Typed`, and `Matrix5x4`, with inline transform, projection, clipping, inversion, determinant, equality, skew, rotate, perspective, quaternion rotation, and typed unit conversion helpers.
- `gfxPoint` and `gfxSize` wrap generic gfx point/size bases and provide matrix transformation and point/size arithmetic.
- Presentation/layout interfaces and helpers include `nsISelectionDisplay`, `nsISelectionController`, selection type conversions, `nsFrameManagerBase`, `nsRect` coordinate/union/pixel-conversion helpers, `nsSupportsWeakReference`, `nsClassHashtable`, `mozilla::ArenaAllocator`, `mozilla::ArenaRefPtr`, `nsPresArena`, `imgINotificationObserver`, `nsIImageLoadingContent`, `Visibility`, `OnNonvisible`, `nsFrameState` bit constants/operators, `ScaleFactor`, `ScaleFactors2D`, `ArrayView`, and the beginning of pixman transform declarations.

## Control Flow

- The JS compile-option classes use constructor defaulting plus fluent setter methods. `OwningCompileOptions::setIntroductionInfo` has one visible failure path: it calls `setIntroducerFilename`, returns `false` on failure, then records introduction metadata and returns `true`.
- `CompileOptions` copy constructors copy POD options, borrow filename/source map pointers, and root element/attribute/script handles. Its setters mutate fields and return `*this`.
- RAII helpers encode entry/exit behavior: `JSAutoByteString` frees/clears encoded buffers; `AutoSaveExceptionState` can drop or restore exception state; `AutoSetAsyncStackForNewCalls`, `AutoHideScriptedCaller`, `FirstSubsumedFrame`, and weak-reference helpers manage state in constructors/destructors.
- Principal helpers use branch-heavy fast paths. `BasePrincipal::FastEquals` first compares principal kind, handles null/system by pointer identity, codebase by origin atoms, and expanded principals by origin. Fast subsumption falls back to virtual `Subsumes`/`SubsumesInternal` when equality or document-domain shortcuts are insufficient.
- Referrer policy parsers normalize input to lowercase and map recognized literals to enum values, with different defaults for metadata content (`empty` becomes no-referrer) and attribute content (`empty` becomes unset).
- Style and style-set APIs are mostly declarations, but `StyleSetHandle::Ptr` decodes a tagged pointer: low bit set means Servo, clear means Gecko. Callers then dispatch through inline methods defined elsewhere.
- Matrix code contains the densest inline control flow. It handles determinant/inversion failure, perspective projection, homogeneous-coordinate division, 4-plane clipping with bounded vertex output, fuzzy equality, singular checks, identity/translation tests, and rotation/skew mutation.
- Allocation helpers use fast/slow paths. `ArenaAllocator::Allocate` aligns nonzero sizes, tries the current arena chunk, allocates a new chunk if needed, and aborts on infallible OOM. `Clear` walks chunk links and frees each. `ArenaRefPtr::assignFrom` deregisters and registers with `nsPresArena` when moving across arenas.
- `nsRect` conversion helpers choose rounding direction based on whether the target is outside, inside, or nearest pixels; saturated union clamps dimensions to the coordinate limit.
- `nsFrameState` is an enum-backed bitfield with overloaded bitwise operators; many constants intentionally reuse bit positions for frame-class-specific state.

## State and Data Ownership

- JS handles and roots appear throughout: `RootedObject`, `RootedString`, `RootedScript`, `PersistentRooted*`, `MutableHandle*`, and `Handle*` tie API use to SpiderMonkey GC rooting rules.
- Compile options store a mix of borrowed pointers (`filename_`, `introducerFilename_`, `sourceMapURL_`) and rooted JS object/script/string references. `OwningCompileOptions` owns copied strings through methods defined outside this chunk.
- `JSAutoByteString` owns `mBytes` when initialized or encoded, frees it with `JS_free` in the destructor, and can clear via `js_free`.
- Error types track ownership flags: `JSErrorBase::ownsMessage_` controls message freeing, and `JSErrorReport::ownsLinebuf_` controls line buffer freeing.
- `PerformanceGroup` stores recent cycle/tick/CPOW counters, current iteration, active/use flags, owner stopwatch pointer, and manual `refCount_`.
- Principal and security objects carry refcounted XPCOM ownership through `nsCOMPtr`, `RefPtr`, and `already_AddRefed`; `BasePrincipal` stores CSP/preload CSP refs, origin atoms, origin attributes, kind, and initialization/domain flags.
- `StyleSheet` stores parent/next pointers, document and owning-node raw pointers, media as `RefPtr`, title string, parsing mode, backend type, disabled/document-association flags, and an inner `StyleSheetInfo*`.
- Graphics matrix structs expose raw component arrays via unions, so bindings must preserve layout and aliasing expectations.
- Arena state is centralized in linked arena chunks, free-list hashtables, and `mArenaRefPtrs` tracking object IDs for arena-held ref pointers.

## Dependencies

- SpiderMonkey dependencies include `JSContext`, `JSObject`, `JSFunction`, `JSScript`, `JSString`, `JS::Value`, `jsid`, `SourceBufferHolder`, `AutoObjectVector`, `OffThreadCompileCallback`, `JSErrorCallback`, `JSPrincipals`, `JSStructuredCloneReader/Writer`, and many handle/rooting templates defined earlier or outside this chunk.
- Mozilla core dependencies include `nsISupports`, `nsresult`, `nsIID`, `nsCID`, `nsAString`, `nsACString`, `nsString`, `nsCString`, `nsTArray`, `nsCOMPtr`, `RefPtr`, `already_AddRefed`, `ErrorResult`, `GlobalObject`, `Promise`, `Optional`, `Sequence`, `DictionaryBase`, and cycle collection support.
- Security/origin code depends on `nsIURI`, `nsIChannel`, `nsILoadContext`, `nsIDocShell`, `nsIDOMDocument`, `nsIContentSecurityPolicy`, `JS::MutableHandleValue`, and first-party-isolation prefs.
- Style and layout code depends on `StyleBackendType`, `css::SheetParsingMode`, `SheetType`, `LazyComputeBehavior`, `TreeMatchContext`, `EventStates`, `nsStyleContext`, `nsStyleSet`, `ServoStyleSet`, `nsPresContext`, `nsIDocument`, `nsINode`, `css::Rule`, `css::GroupRule`, `css::ImportRule`, `dom::MediaList`, `dom::CSSRuleList`, and `dom::SRIMetadata`.
- Graphics/math code depends on `Float`, typed point/rect/size classes, `UnknownUnits`, `Maybe`, `Some`, `Nothing`, `FuzzyEqualsMultiplicative`, `UnspecifiedNaN`, trigonometric C library calls, and numeric limits.
- Tail pixman declarations depend on external C ABI types and functions from pixman/cairo-renamed headers.

## Risks and Binding Concerns

- This chunk mixes declarations with inline implementation and generated/preprocessed line directives. Bindgen consumers need stable handling of namespaces, overloaded functions, default arguments, templates, deleted assignment operators, and final/override annotations.
- Many APIs expose raw pointer ownership conventions that are not visible in signatures. ArrayBuffer contents, encoded strings, error line buffers, XPCOM out parameters, arena allocations, and `already_AddRefed` returns require external ownership rules.
- Tagged pointer use in `StyleSetHandle::Ptr` assumes pointer alignment and low-bit availability. Misrepresenting `uintptr_t mValue` or downcast methods would break Gecko/Servo dispatch.
- `nsFrameState` reuses bit positions for type-specific states. Treating all enum constants as globally independent flags can produce misleading analyses.
- Matrix and rectangle helpers perform divisions by determinant, homogeneous `w`, depth, or scale factors after limited checks. Callers must respect singular and zero-depth constraints.
- Arena allocation is not thread-safe in this visible code and uses raw `malloc/free`, placement new, and manual registration of arena ref pointers.
- Security-sensitive principal methods depend on virtual implementations and origin-attribute equality rules outside this chunk; inline fast paths alone are not sufficient to understand full access-control behavior.

## Unresolved Cross-Chunk References

- Definitions of most `extern` SpiderMonkey APIs, compile-option copy helpers, `OwningCompileOptions` constructors/destructor/string-copying methods, `JSErrorBase::freeMessage`, `JSErrorReport::freeLinebuf`, `ForOfIterator` internals, async stack helpers, performance monitoring internals, and wasm/asm.js cache implementation are outside this range.
- Core type definitions for JS handles/roots, XPCOM base classes, strings, arrays, WebIDL dictionary machinery, cycle collection, DOM binding helpers, and refcounting macros are earlier chunks.
- `BasePrincipal` virtual implementations, `OriginAttributes` suffix/origin parsing bodies, first-party-isolation static storage, and principal serialization/destruction logic are outside this chunk.
- `StyleSheet` method bodies, Gecko/Servo stylesheet implementations, `StyleSetHandle::Ptr` forwarding method definitions, pseudo-element flag data, and style-rule mutation checks continue outside this chunk.
- Matrix helper bodies such as `Matrix::TransformBounds`, `Matrix::Rotation`, `NudgeToIntegers`, `SafeTangent`, and `FlushToZero` are declared or used here but implemented elsewhere.
- `nsIPresShell.h` continues after the chunk. The final visible section enters `pixman.h` and ends mid declaration at `_moz_pixman_f_transform_point_3d`, so the pixman API list is incomplete in this chunk.
