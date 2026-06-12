# Chunk Research: chunk_b9c6027b850c_0015

Source: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 142413-153672

## Scope

This chunk is a preprocessed slice of Gecko/DOM binding headers embedded in `stylo.hpp`. It begins inside the generated `PrototypeTraits` specialization table, includes DOM binding support types from `DOMJSClass.h`, `DOMJSProxyHandler.h`, `Exceptions.h`, `RootedDictionary.h`, and then pulls in a large part of `nsIDocument.h` plus supporting XPCOM/service/expiration/profiler/JS utility headers. It ends at the close of `mozilla::dom::ProtoAndIfaceCache`.

## APIs And Types

- Generated DOM prototype metadata: many `template <> struct PrototypeTraits<prototypes::id::...>` specializations assign a `Depth` enum for interfaces from `ScriptProcessorNode` through `mozRTCSessionDescription`; `NamesOfInterfacesWithProtos(unsigned int)` is declared immediately after the table.
- DOM binding class metadata:
  - `ResolveOwnProperty`, `EnumerateOwnProperties`, `DeleteNamedProperty`, and `PropertyEnabled` callback typedefs.
  - `ConstantSpec`, `PrefableDisablers`, `Prefable<T>`, `NativePropertiesN<N>`, `NativePropertiesHolder`, and `NativePropertyHooks`.
  - `DOMObjectType`, `DOMJSClass`, and `DOMIfaceAndProtoJSClass`, including helpers `IsInstance`, `IsInterfacePrototype`, `FromJSClass`, and `ToJSClass`.
  - Global prototype/cache helpers: `DOMGlobalHasProtoAndIFaceCache`, `HasProtoAndIfaceCache`, and `GetProtoAndIfaceCache`.
- DOM proxy support:
  - `BaseDOMProxyHandler` extends `js::BaseProxyHandler` with property descriptor, key enumeration, prototype, watch/unwatch hooks, plus pure virtual `ownPropNames` and `getOwnPropDescriptor`.
  - `DOMProxyHandler` adds define/delete/preventExtensions/isExtensible/set/custom-set behavior and expando object management.
  - `ShadowingDOMProxyHandler`, `IsDOMProxy`, `GetDOMProxyHandler`, `GetArrayIndexFromId`, `IsArrayIndex`, and overloads of `FillPropertyDescriptor`.
- Exception and rooting helpers:
  - XPCOM interfaces `nsIStackFrame` and `nsIException`.
  - DOM exception functions `Throw`, `ThrowAndReport`, `ThrowExceptionObject`, `CreateException`, `GetCurrentJSStack`, and `exceptions::CreateStack`.
  - `NonRefcountedDOMObject`.
  - `RootedDictionary<T>` and `NullableRootedDictionary<T>` as `JS::CustomAutoRooter` wrappers.
- Document and parser/service dependencies:
  - `nsIDocumentObserver`, `nsILoadGroup`, `nsIRequestObserver`, `nsIStreamListener`, `nsITokenizer`, `nsIDTD`, `nsIParser`, `nsIServiceManager`, `nsIFactory`, `nsIUUIDGenerator`, `nsURIHashKey`, `UseCounter`, content-list factory functions, and `nsExpirationTracker`.
- Main document abstraction:
  - `nsIDocument : nsINode, mozilla::dom::DispatcherTrait` dominates the chunk.
  - Public APIs cover document loading, URI/base URI/referrer/CSP/HSTS state, character set and content type, shell and BFCache access, parent/subdocument links, viewport, anonymous content, selector cache, stylesheets, style backend selection, script globals, window IDs, fullscreen/pointer lock/orientation, observer/update/load notification, parser reset, XML declaration, type checks, element creation, security/channel state, property tables, lifecycle/destruction/onload, links, geometry queries, mutation dispatch bookkeeping, external resources, visibility/activity/event suppression, static clone/template/import handling, preloading, warnings/use counters, Web IDL document APIs, XPath/touch APIs, font sets, tracking scripts, intersection observers, task dispatch, and flash/third-party classification.
  - Nested/related types include `PageUnloadingEventTimeStamp`, `SelectorCacheKey`, `SelectorCache`, `ExternalResourceLoad`, `DeprecatedOperations`, `DocumentWarnings`, `DocumentTheme`, `ElementCallbackType`, `FrameRequestCallbackList`, and many internal enums/bitsets.
  - State fields include URI/referrer/base/load group pointers, HSTS table, style loaders/sheets, node info manager, image/font/animation resources, activity observers, property tables, collections, timestamps, dozens of bitfield flags, ready/style/type/visibility enums, script globals, channels, shell/cache pointers, counters, callback arrays, weak tracking nodes, use-counter bitsets, doc group, and script tracking hash.
  - Factory functions declared after the class include `NS_NewHTMLDocument`, `NS_NewXMLDocument`, `NS_NewSVGDocument`, `NS_NewImageDocument`, `NS_NewVideoDocument`, `NS_NewDOMDocument`, `NS_NewXBLDocument`, and `NS_NewPluginDocument`.
  - Inline `nsINode` owner-document helpers are defined against `nsIDocument`.
- Profiling and JS utilities:
  - Gecko profiler free functions for init/shutdown/start/stop/pause/resume, backtraces, profile export, thread register/sleep/wake, JS interrupt callback, time/logging, markers, OOP profile coordination, and buffer info.
  - `js::ProfileEntry` stores sampled stack entries with CPP/JS flags, category flags, labels, dynamic strings, stack/script pointer, line/PC data, and tracing support.
  - `mozilla::detail::ThreadLocal<T>` simplified thread-local wrapper.
  - `ProfilerMarker`, `ProfilerLinkedList<T>`, `ProfilerSignalSafeLinkedList<T>`, and `PseudoStack`, with fixed `mStack[1024]`, pending markers, sleep state, JS sampling state, and context integration.
  - Memory reporter interfaces `nsIMemoryReporterCallback`, `nsIMemoryReporter`, `nsIFinishReportingCallback`, and `nsIMemoryReporterManager`, plus distinguished amount registration functions and tab-size callbacks.
  - RAII helpers: `SamplerStackFrameRAII`, `SamplerStackFrameDynamicRAII`, `GeckoProfilerInitRAII`, `GeckoProfilerThreadSleepRAII`, `GeckoProfilerThreadWakeRAII`, `GeckoProfilerTracingRAII`, and `AutoProfilerRegister`.
  - `GeckoProfilerReporter`.
  - `nsJSUtils` static helpers and nested `ExecutionContext` for JS compile/execute/module evaluation, plus `AssignJSString`, `AssignJSFlatString`, and `nsAutoJSString`.
- XPCOM/XPConnect and binding helpers:
  - `nsIClassInfo`, `nsIXPCScriptable`, `nsXPCClassInfo`, `xpcObjectHelper`, and `qsObjectHelper`.
  - `nsWrapperCache` inline methods for wrapper exposure, live-wrapper checks, tracing decisions, and wrapper marking.
  - Binding utilities `UnwrapArg`, `ThrowInvalidThis`, `IsDOMClass`, `IsDOMIfaceAndProtoClass`, `UnwrapDOMObject`, `UnwrapPossiblyNotInitializedDOMObject`, `GetDOMClass`, `UnwrapDOMObjectToISupports`, `IsDOMObject`, `UnwrapObject`, and `IsConvertibleToDictionary`.
  - `ProtoAndIfaceCache` with `ArrayCache` and `PageTableCache`, plus public `EntrySlotIfExists`, `EntrySlotOrCreate`, `EntrySlotMustExist`, `Trace`, and `SizeOfIncludingThis`.

## Control Flow

- `PrefableDisablers::isEnabled` short-circuits on non-exposed globals, disabled flag, secure-context mismatch, and optional runtime enabled callback. `Prefable<T>::isEnabled` fast-paths when `disablers` is null.
- DOM class/prototype helpers are mostly reinterpret-cast based adapters from JS engine class pointers to DOM-specific metadata. `HasProtoAndIfaceCache` first checks the JS global class flag before reading the reserved cache slot.
- `GetArrayIndexFromId` fast-paths integer jsids, treats the interned `length` id as not an array index, rejects non-atoms and likely lowercase property names, then asks SpiderMonkey to parse an atom string as an array index.
- `FillPropertyDescriptor` overloads centralize descriptor object/value/attributes/getter/setter initialization.
- `nsExpirationTracker` maintains generational arrays. `AddObjectLocked` starts a timer on the first object in a generation, records generation/index in each object's `nsExpirationState`, and appends. `RemoveObjectLocked` swaps the last object into the removed slot. `MarkUsedLocked` moves old-generation objects to the newest generation. `AgeOneGenerationLocked` expires a generation by repeatedly calling `NotifyExpiredLocked`, compacts it, and rotates `mNewestGeneration`. Low-memory observer ages all generations.
- `nsIDocument::PageUnloadingEventTimeStamp` is RAII: it sets the unload timestamp only if currently null, and clears it on destruction only if this object set it. Many `nsIDocument` methods are inline accessors/mutators; pure virtual methods delegate behavior to concrete document subclasses.
- `SelectorCache` lazily initializes via `GetSelectorCache()` and uses an expiration tracker to drop cached selector lists.
- Fullscreen, pointer lock, orientation, load/update notification, style updates, and resource/preload methods are declared here but implemented elsewhere; control flow is visible mainly as virtual dispatch and simple state guards.
- `mozAutoSubtreeModified` calls `MutationEventDispatched` on the previous owner before replacing target/owner, then calls `WillDispatchMutationEvent` for the new owner.
- Profiler flow:
  - `profiler_call_enter` asserts global profiler state, fetches `tlsPseudoStack`, pushes a `ProfileEntry` if a stack exists, and returns the stack handle.
  - `profiler_call_exit` asserts profiler state and pops only when the handle is non-null.
  - `PseudoStack::push` handles overflow by incrementing `mStackPointer` without writing beyond the fixed array; `stackSize` clamps to array length.
  - JS sampling transitions are atomic request states consumed by `pollJSSampling`, which enables/disables SpiderMonkey profiling stack integration.
  - Sleep handling uses atomic compare/exchange to decide whether a sleeping thread's last sample can be duplicated.
- `nsAutoJSString::init` converts strings directly, object values to the literal `"[Object]"`, and other values through `JS::ToString`.
- `UnwrapObject` checks whether a JS object is a DOM class; if not, it attempts checked wrapper unwrapping, then validates the prototype chain depth against `PrototypeTraits<PrototypeID>::Depth` before extracting the native private slot.
- `ProtoAndIfaceCache` selects storage in the constructor based on `Kind`: `WindowLike` uses a dense `ArrayCache`; `NonWindowLike` uses lazily allocated fixed-size pages. Public methods dispatch to the active union arm based on `mKind`.

## State And Data Layout

- Prototype depths are compile-time constants attached to generated `prototypes::id` enum values. They are consumed later by `UnwrapObject` for native type checks.
- `NativePropertiesN<N>` stores up to seven property categories as compact bitfields plus an array of `Trio` records containing prefables, ids, and specs. Static asserts fix its ABI-size expectations.
- `DOMJSClass` embeds `js::Class` first, then interface-chain metadata, hooks, global/prototype callbacks, and cycle-collection participant. `DOMIfaceAndProtoJSClass` similarly embeds `js::Class` first and stores object type, prototype id, depth, hooks, stringifier text, and parent-prototype getter.
- DOM proxy objects reserve proxy slot 0 for expandos; the binding utilities assert that the DOM object slot matches proxy private slot 0.
- `nsIDocument` is state-heavy and mixes owning/ref-counted pointers (`RefPtr`, `nsCOMPtr`), weak pointers (`nsWeakPtr`, raw document/window pointers), hashtables, bitsets, arrays, and bitfields. Bindgen consumers should expect a very large opaque C++ class surface rather than stable POD-like layout.
- `nsExpirationState` uses 4 bits for generation and 28 bits for index; `nsExpirationTracker` requires `2 <= K <= 15`.
- `ProfileEntry` stores volatile fields because profiler sampling can inspect entries asynchronously. `PseudoStack` has a fixed 1024-entry stack and signal-safe marker list guard.
- `ProtoAndIfaceCache::PageTableCache` uses 16-entry pages and an array sized from `kProtoAndIfaceCacheCount`; missing pages mean missing cache entries.

## Dependencies

- SpiderMonkey JS engine types and APIs: `JSContext`, `JSObject`, `JSClass`, `js::Class`, `JS::Handle`, `JS::MutableHandle`, `JS::Heap`, `JS::Value`, `JSTracer`, `JSScript`, `jsbytecode`, `JS::PropertyDescriptor`, proxy handlers, compartments, wrappers, atom/string helpers, GC marking, profiling stack functions, and JS compilation/module APIs.
- Gecko DOM binding generated namespaces: `mozilla::dom::prototypes`, `constructors`, `namedpropertiesobjects`, `DocumentBinding`, `ElementCreationOptionsOrString`, `VisibilityState`, `FlashClassification`, and numerous DOM classes.
- XPCOM fundamentals: `nsISupports`, `nsresult`, `nsIID`, `nsCID`, `nsCOMPtr`, `RefPtr`, `already_AddRefed`, `nsCOMPtr_helper`, `CallQueryInterface`, `do_QueryInterface`, service/component manager helpers, memory reporters, observer service, timers, event targets, and refcount macros expanded into declarations.
- Gecko layout/content types: `nsINode`, `Element`, `nsIContent`, style sheets/loaders, pres shell/context, docshell/window types, channels/load groups, parser interfaces, principals, URI types, mutation observers, property tables, animation/image/font resources, and media/query/touch/XPath types.
- Mozilla utility types: `Array`, `ArrayLength`, `Atomic`, `TimeStamp`, `Maybe`, `UniquePtr`, `Vector`, `LinkedList`, `MallocSizeOf`, `DebugOnly`, `TaskCategory`, logging, services, and `std::bitset`.
- Standard and system dependencies appear through preprocessed includes, notably libstdc++ `bitset`, `stdlib.h`, `FILE`, `va_list`, `memset`, and `abort`.

## Risks And Bindgen Notes

- This range is preprocessed C++ with many macros expanded into `do { } while (0)` assertion shells, attributes, table-driven QI declarations, bitfield declarations, and static asserts. Rust bindgen output may be noisy and sensitive to compiler/target ABI details.
- The chunk starts in the middle of a `PrototypeTraits` specialization sequence and ends exactly at a class close; the preceding primary template, enum declarations, and following binding utility declarations are outside this chunk.
- `DOMJSClass::FromJSClass` and related helpers rely on `js::Class` being the first field and use reinterpret casts. Layout changes outside this chunk would be ABI-sensitive.
- `NativePropertiesN<N>` uses compact bitfields and reinterpret upcasts to `NativePropertiesN<7>`; this is fragile for automatic layout translation.
- `ProtoAndIfaceCache` stores a tagged union of owning raw pointers. Correctness depends on `mKind`; a binding that treats both union arms as live would be wrong.
- `PageTableCache::EntrySlotMustExist` assumes the page already exists; the assertion macro is stripped to an empty block here, so null dereference risk is only visible by control-flow inspection.
- `PseudoStack` and `ProfileEntry` are intentionally sampled asynchronously; volatile fields, atomics, and signal-safe list access are semantic requirements, not incidental qualifiers.
- Many `nsIDocument` methods are pure virtual and many fields are protected/private. Generated bindings should avoid assuming constructibility or direct field stability.
- `nsURIHashKey::HashKey` hashes URI specs and ignores errors from `GetSpec`, while equality calls `Equals`; hash/equality behavior depends on external URI implementations.
- Several helpers assume main-thread or profiler-global invariants and call crash/abort paths when violated; preprocessor expansion obscures those invariants.

## Unresolved Cross-Chunk References

- Definitions for the generated `prototypes::id`, `constructors::id`, `namedpropertiesobjects::id`, primary `PrototypeTraits` template, and earlier prototype specializations are outside this chunk.
- Implementations for most declared virtual/document APIs live in concrete document classes outside this range.
- The concrete definitions of `nsINode`, `DispatcherTrait`, `nsWrapperCache`, `nsXPCOMCycleCollectionParticipant`, `TraceCallbackFunc`, `ParentObject`, and many DOM classes are outside this chunk.
- `DocumentBinding` declarations referenced near the `nsIDocument` include boundary depend on generated binding code outside this range.
- SpiderMonkey functions used by DOM/proxy/profiler helpers are external to this file slice.
- Profiler globals `gPS` and `tlsPseudoStack` are declared here but initialized/owned elsewhere.
- `ProtoAndIfaceCache` depends on cache index continuity enforced by the static assert; the enum definitions proving that continuity are not visible here.
