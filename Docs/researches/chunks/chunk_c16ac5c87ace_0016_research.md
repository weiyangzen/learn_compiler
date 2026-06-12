# Chunk Research: chunk_c16ac5c87ace_0016

Source: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 153673-164169

## Scope

This chunk is a preprocessed slice crossing several Mozilla/Gecko headers embedded in `stylo.hpp`. It begins in `mozilla/dom/BindingUtils.h`, continues through generated DOM binding support (`ToJSValue.h`, `WindowBinding.h`, `ElementBinding.h`, `DOMRectBinding.h`, `IntersectionObserverBinding.h`), layout/presentation headers (`ScrollbarStyles.h`, `nsPresContext.h`, `DisplayItemClip.h`, `nsIScrollableFrame.h`), gfx logging and APZ metadata (`mozilla/gfx/Logging.h`, `FrameMetrics.h`), and ends mid-enumeration in `nsCSSKeywordList.h`.

Most code is declarations and inline/template glue used by bindgen to model WebIDL, XPCOM, JSAPI, layout, scrolling, and style types. The chunk contains important ownership, wrapper, rooting, compartment, and scroll-state invariants even where executable bodies are small.

## APIs And Types

### DOM binding cache and wrapper utilities

- `AllocateProtoAndIfaceCache`, `TraceProtoAndIfaceCache`, and `DestroyProtoAndIfaceCache` manage `ProtoAndIfaceCache` instances stored in reserved slots on DOM globals.
- `CreateInterfaceObjects`, `DefineProperties`, `DefineUnforgeableMethods`, `DefineUnforgeableAttributes`, `DefineConstants`, `Constructor`, and Xray helpers are declared as central binding setup and cross-compartment property APIs.
- Trait templates detect native capabilities:
  - `NativeHasMember<T>` detects `GetParentObject` and `WrapObject`.
  - `IsSmartPtr<T>` detects a `get()` method.
  - `IsRefcounted<T>` detects `AddRef` and `Release`, with an `nsISupports` static assertion.
- JS wrapping helpers include `MaybeWrapStringValue`, `MaybeWrapObjectValue`, `MaybeWrapObjectOrNullValue`, `MaybeWrapNonDOMObjectValue`, `MaybeWrapNonDOMObjectOrNullValue`, and `MaybeWrapValue`.
- DOM reflector creation flows through `binding_detail::DoGetOrCreateDOMReflector`, `GetOrCreateDOMReflector`, and `GetOrCreateDOMReflectorNoWrap`.
- New non-wrapper-cached objects are wrapped by overloads of `WrapNewBindingNonWrapperCachedObject` for raw/refcounted pointers, `nsAutoPtr`, smart pointers, and references.
- XPCOM fallback wrapping uses `NativeInterface2JSObjectAndThrowIfFailed`, `HandleNewBindingWrappingFailure`, `WrapObject`, `WrapNativeISupports`, `WrapNativeFallback`, `WrapNativeHelper`, and `FindAssociatedGlobal`.
- GC integration is represented by `SequenceTracer`, `SequenceRooter`, `RecordRooter`, `RootedUnion`, and `NullableRootedUnion`.
- Global construction uses `CreateGlobalOptions<T>`, a specialization for `nsGlobalWindow`, and `CreateGlobal<T, GetProto>`.
- Object lifetime helpers include `BindingJSObjectCreator`, `DeferredFinalizerImpl`, `DeferredFinalizer`, `AddForDeferredFinalization`, `PreserveWrapper`, and `GetCCParticipant`.

### Conversion and WebIDL generated glue

- `FindEnumStringIndexImpl` and `FindEnumStringIndex` convert JS strings to enum indices using `EnumEntry` tables.
- `ConvertJSValueToString`, `ConvertJSValueToUSVString`, `ConvertIdToString`, and `ConvertJSValueToByteString` provide WebIDL string conversion.
- `ToJSValue` overloads cover strings, booleans, integers, floats, doubles, callback objects, `nsWrapperCache` objects, typed arrays, `nsISupports`, smart pointers, dictionaries, rooted/heap JS values, JS objects, `nsresult`, `ErrorResult`, owning unions, raw pointers, `Promise`, C arrays, and Gecko arrays.
- `ExternalOrWindowProxy` and `OwningExternalOrWindowProxy` are generated union wrappers for `External` or `nsPIDOMWindowOuter*`/`RefPtr<nsPIDOMWindowOuter>`.
- Dictionaries in this chunk include `IdleRequestOptions`, `ScrollOptions`, `ScrollToOptions`, `ScrollIntoViewOptions`, `DOMRectInit`, `IntersectionObserverEntryInit`, and `IntersectionObserverInit`.
- Callback wrappers include `FrameRequestCallback`, `IdleRequestCallback`, and `IntersectionCallback`, plus fast binding-detail variants.
- Binding namespaces expose generated APIs for `ChromeWindowBinding`, `WindowBinding`, `ElementBinding`, `DOMRectBinding`, `DOMRectReadOnlyBinding`, `IntersectionObserverBinding`, and `IntersectionObserverEntryBinding`.

### Layout, presentation, scrolling, and geometry

- `ScrollbarStyles` stores overflow/scroll behavior and scroll snap style fields; helpers compare all fields, detect both-direction hidden scrollbars, and resolve smooth-scroll behavior.
- `nsPresContext` is declared with many presentation-state APIs: shell/document access, style managers, media feature changes, zoom, font preferences, unit conversion, viewport scrollbar state, bidi state, theme/UI changes, paint invalidation, restyle/reflow counters, interruption, root/document flags, and many protected update hooks.
- `nsRootPresContext` extends `nsPresContext` with root-only paint timers, plugin geometry update handling, will-paint observers, and DOM generation tracking.
- `DisplayItemClip` describes rectangular and rounded-rect clips and exposes clipping, intersection, region, path, movement, comparison, and serialization helpers.
- `nsIScrollbarMediator` defines scrollbar operation callbacks for page/whole/line scrolling, thumb movement, visibility, scrollbar activity, side, and repaint suppression.
- `FrameMetrics`, `ScrollSnapInfo`, `LayerClip`, `ScrollMetadata`, `ScrollableLayerGuid`, and `ZoomConstraints` model async panning/zooming metadata, scroll generation state, display ports, clipping, scroll parents, container scrolling, APZ disable flags, and zoom bounds.
- `nsIScrollableFrame` is a pure virtual scrolling interface that combines geometry queries, scroll commands, listener management, async scroll/APZ state, display-port decisions, metadata computation, snap info, drag scrolling, and root scroll-frame identification.
- `DOMRectReadOnly`, `DOMRect`, and `DOMRectList` expose DOM geometry wrappers, XPCOM interfaces, parent tracking, JS wrapping, mutable rectangle fields, and indexed list access.

### Messaging, prefs, logging, and style keyword data

- `nsIMessageListener`, `nsIMessageListenerManager`, `nsIMessageSender`, `nsIMessageBroadcaster`, `nsISyncMessageSender`, message-manager globals, frame/process script loaders, and content/process message managers are XPCOM-style abstract interfaces with COM IID metadata.
- `AutoRestore<T>` is a small RAII helper that saves a referenced value and restores it on destruction.
- NSPR environment functions `PR_GetEnv`, `PR_GetEnvSecure`, `PR_SetEnv`, and `PR_DuplicateEnvironment` are declared.
- `StaticPresData` and `LangGroupFontPrefs` provide global/static font preference and border-width storage.
- libstdc++ `basic_stringbuf`, `basic_istringstream`, `basic_ostringstream`, and `basic_stringstream` internals are included because gfx logging depends on `std::stringstream`.
- `mozilla::gfx::Logging` defines log levels, `LogReason`, `BasicLogger`, `CriticalLogger`, `LogForwarder`, `NoLog`, `LogOptions`, `Hexa`, `Log<L, Logger>`, `DebugLog`, `WarningLog`, `CriticalLog`, and tree logging helpers.
- `StyleComplexColor` models CSS colors that may be numeric, currentcolor, or auto.
- The chunk ends in `nsCSSKeyword` enumeration data generated from `nsCSSKeywordList.h`; the enum is not complete in this chunk.

## Control Flow

- Proto/interface cache lifecycle is simple but stateful: allocation creates a `ProtoAndIfaceCache`, stores it into a reserved slot, tracing retrieves it only when present, and destruction deletes it only if the global advertises a cache.
- Value wrapping branches on JS value kind and compartment/zone:
  - Strings outside the context zone call `JS_WrapValue`.
  - Objects outside the context compartment call `JS_WrapValue`.
  - Same-compartment DOM objects may be outerized via `TryToOuterize`.
  - Symbols are marked cross-zone instead of wrapped.
- `DoGetOrCreateDOMReflector` first uses an existing native wrapper, otherwise requires the native to plausibly be a DOM binding and calls `value->WrapObject`. It then decides whether to outerize or wrap into the current compartment based on same-compartment status, native type, and the no-wrap/wrap policy.
- `WrapNewBindingNonWrapperCachedObject` unwraps wrapper scopes with `js::CheckedUnwrap`, enters the unwrapped compartment, wraps any supplied prototype, calls native `WrapObject`, transfers ownership for `nsAutoPtr` inputs, then returns a JS value wrapped into the caller compartment.
- Enum conversion converts the input to a JS string, inspects Latin1 vs two-byte storage under `AutoCheckCannotGC`, performs length and byte/code-unit comparison against an `EnumEntry` table, and either returns the found index or invokes the fatal/nonfatal `EnumValueNotFound` specialization.
- Sequence and record tracing recursively dispatches by element category: raw JS object/value roots, nested sequences, dictionaries, typed arrays, owning unions, nullable values, and records. Rooter classes choose the active union member by a local enum.
- `FindAssociatedGlobal` wraps or reuses a native wrapper, finds the cross-compartment global, and optionally maps into XBL scope.
- `BindingJSObjectCreator` uses destructor cleanup as a failure guard: if initialization has not succeeded, reserved/proxy private slot zero is cleared to avoid leaving a JS object pointing at an owned native.
- Deferred finalization appends native pointers into segmented vectors of the right smart-pointer flavor, then pops and releases a requested slice until the vector is empty.
- `CreateGlobal` installs a global trace hook, creates a JS global, enters its compartment, stores the native in reserved slot zero, AddRefs the native, sets the wrapper cache, allocates the proto/interface cache, optionally initializes standard classes, splices the generated prototype, and makes the prototype immutable.
- Callback `Call` helpers establish a `CallSetup`, convert `this` values with `ToJSValue` when needed, propagate conversion failure through `ErrorResult`, and delegate to private JS-call implementations.
- `nsPresContext` inline setters frequently update state and schedule follow-up work. Examples: visible-area changes set `mPendingViewportChange` and post media-feature updates; font-size and zoom setters trigger style/media recalculation; RAII `InterruptPreventer` temporarily disables interrupt state and restores it on destruction.
- `FrameMetrics` computations derive composited CSS sizes/rects from composition bounds and zoom, expand scrollable rects to at least composited size, calculate scroll range, update scroll offset/generation state, and tag scroll updates as main-thread, pending, user-action, or restore.
- `Log` lazily builds a `std::stringstream` message only if the selected logger says output is enabled; destruction flushes, optional prefixes and crash actions are added during initialization/write.

## State And Ownership

- DOM binding state is stored in JS reserved slots, wrapper caches, `JS::Heap<JSObject*>` caches, `JS::Rooted` handles, and native smart pointers.
- Ownership is type-directed:
  - Refcounted WebIDL natives use `RefPtr`.
  - XPCOM `nsISupports` uses `nsCOMPtr` or reinterpret casts in specialized paths.
  - Non-refcounted DOM objects use `nsAutoPtr` or the `OwnedNative` fallback inside `BindingJSObjectCreator`.
  - `already_AddRefed` is downcast by `StrongOrRawPtr`.
- Generated unions store an explicit `mType` plus a `UnionMember` union; `Uninit` dispatches to the matching destructor and resets the tag.
- Dictionary and callback objects expose `TraceDictionary`, `TraceUnion`, and `Trace` hooks to keep embedded JS references visible to GC.
- `nsPresContext` owns or references a large amount of presentation state: document, shell, device context, refresh driver, managers, theme, timers, color/font prefs, viewport geometry, text/full zoom, interaction timestamps, invalidation transactions, telemetry scroll metrics, and many compact bitfield flags.
- `FrameMetrics` and `ScrollMetadata` are value types with equality operators and many setters/getters. State is used across process/layer boundaries and is friend to `IPC::ParamTraits`.
- `DOMRect` stores mutable doubles for x/y/width/height; `DOMRectList` stores `RefPtr<DOMRect>` entries and a parent `nsISupports`.
- `StyleComplexColor` uses `mForegroundRatio` sentinels: `0` for numeric color and `255` for currentcolor; `mIsAuto` is orthogonal.

## Dependencies

- Heavy SpiderMonkey JSAPI dependence: `JSContext`, `JSObject`, `JS::Value`, rooted/handle/mutable handles, compartments, zones, ids, strings, wrappers, proxies, classes, native functions, global creation, tracing, standard-class initialization, and prototype operations.
- Gecko DOM/XPCOM dependence: `nsISupports`, `nsWrapperCache`, `nsIGlobalObject`, `nsGlobalWindow`, `nsPIDOMWindowInner/Outer`, `nsIVariant`, `nsIInterfaceRequestor`, `nsIJSID`, `nsIXPConnectWrappedJS`, `AutoEntryScript`, XPCOM message manager interfaces, and cycle collection participants.
- WebIDL generated infrastructure: `DictionaryBase`, `CallbackFunction`, `CallSetup`, `ErrorResult`, `IgnoredErrorResult`, `EnumEntry`, `Prefable`, `NativeProperties`, `NativePropertyHooks`, `ProtoAndIfaceCache`, `GlobalObject`, `NonNull`, `OwningNonNull`, `Nullable`, `Sequence`, `Record`, and generated binding namespaces.
- Layout/style/gfx dependencies: `nsPresContext`, `nsIPresShell`, `nsDeviceContext`, style/restyle managers, `nsStyleCoord`, `nsFont`, `nsIAtom`, `nsRect`, `nsPoint`, `nsMargin`, `nsRegion`, `gfxContext`, `DrawTarget`, `Path`, typed unit geometry, `mozilla::layers`, APZ metadata, and CSS keyword/style value declarations.
- Standard library and NSPR dependencies appear through `std::stringstream`, `std::vector`, `std::string`, `std::min/max`, and `PR_*` environment APIs.

## Risks And Bindgen-Relevant Notes

- The chunk is from a preprocessed file and contains many `#line` jumps. A consumer must not assume the physical chunk maps to a single logical header or namespace region.
- The chunk starts after earlier declarations needed for DOM binding helpers, such as `ProtoAndIfaceCache`, `GetProtoAndIfaceCache`, `DOMGlobalHasProtoAndIFaceCache`, `IsDOMObject`, `GetDOMClass`, and many JSAPI aliases. These are unresolved within this slice.
- Several classes and enums are incomplete because only declarations or partial generated bodies are present. Examples include generated `Init`, `ToObjectInternal`, `Wrap`, constructor, and callback private call implementations.
- Pointer ownership is subtle. Bindgen output must preserve distinction between raw pointers, `RefPtr`, `nsCOMPtr`, `nsAutoPtr`, `already_AddRefed`, and `OwningNonNull`; otherwise wrapper lifetime and deferred finalization semantics are easy to misrepresent.
- The DOM wrapper code relies on JS compartments, reserved slots, rooting, and cross-zone wrapping. Incorrect modeling of `JS::Handle`, `JS::Rooted`, `JS::Heap`, or private values would hide GC/lifetime constraints.
- `BindingJSObjectCreator` destructor intentionally clears private/reserved slot state on failure. Treating it as a passive holder would miss a safety-critical cleanup path.
- Generated union classes use manual tagged-union destruction. Bindgen consumers should expect many accessor methods whose correctness depends on the active `mType`.
- `nsPresContext` has many bitfields and compact state flags. Layout-sensitive consumers should preserve bitfield widths and order as emitted.
- `FrameMetrics` and `ScrollMetadata` are IPC-facing value types. Equality intentionally ignores or includes specific members; any generated bindings/tests comparing layouts should account for `IPC::ParamTraits` friendship and typed-unit fields.
- The libstdc++ `sstream` section is implementation-specific for GCC 6.3.1. It may create large, compiler-version-sensitive bindgen surface area unrelated to Gecko public APIs.
- The chunk ends in the middle of `nsCSSKeyword` enumeration. Any per-file merged report must connect this to the following chunk before treating the enum as complete.

## Unresolved Cross-Chunk References

- Beginning-side references needed from earlier chunks:
  - DOM cache helpers and constants: `ProtoAndIfaceCache`, `JSProto_LIMIT`, `GetProtoAndIfaceCache`, `DOMGlobalHasProtoAndIFaceCache`.
  - Core binding traits and bases: `DictionaryBase`, `AllTypedArraysBase`, `AllOwningUnionBase`, `CallbackObject`, `CallbackFunction`, `UnionMember`, `FastDictionaryInitializer`, `FastCallbackConstructor`.
  - JS/DOM object classification: `IsDOMObject`, `IsDOMClass`, `IsDOMIfaceAndProtoClass`, `DOMJSClass`, `DOMIfaceAndProtoJSClass`, `UnwrapDOMObject`.
  - XPCOM/XPConnect helpers: `xpc_FastGetCachedWrapper`, `qsObjectHelper`, `xpcObjectHelper`, `ToSupports`, `CallQueryInterface`, `do_QueryInterface`.
  - Layout/style primitives: `nsStyleCoord`, `nscoord`, `nsFont`, `nsRect`, typed unit geometry classes, style hints, and many manager classes.
- Ending-side references expected in later chunks:
  - Completion of `nsCSSKeyword` enumeration and related keyword lookup APIs.
  - Full definitions for `DOMIntersectionObserver`, `DOMIntersectionObserverEntry`, and `nsCSSValue`.
  - Implementations for many declared `nsPresContext`, `nsRootPresContext`, `nsIScrollableFrame`, `DisplayItemClip`, and generated WebIDL functions.
  - Continuation of `Element.h` and style/CSS declarations that begin after the intersection observer and DOMRect binding section.

