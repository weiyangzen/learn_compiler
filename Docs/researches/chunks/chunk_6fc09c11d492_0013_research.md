# Chunk Research: chunk_6fc09c11d492_0013

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`  
Line range: 119873-129707

## Scope And Provenance

This chunk is a preprocessed slice of Mozilla/SpiderMonkey and DOM binding headers embedded in the oversized `stylo.hpp` bindgen test input. Preprocessor line markers show the chunk begins inside `jsfriendapi.h`, moves through generated DOM binding support for `ImageBitmapBinding.h`, `CallbackObject.h`, `ScriptSettings.h`, `nsJSEnvironment.h`, `xpcpublic.h`, and ends inside GCC libstdc++ deque internals pulled by `CycleCollectedJSContext.h`.

The content is mostly declarations, inline helpers, generated union wrappers, XPCOM interface declarations, and low-level layout-sensitive C++ templates. It is important for bindgen because it presents many C++ features and ABI-sensitive patterns: nested namespaces, deleted copy operations, unions with placement construction, bitfields, virtual interfaces, `static_assert` layout checks, overloaded functions, inline reinterpret casts, ref-counting macros expanded into methods, and standard-library templates.

## APIs And Types Visible In This Chunk

The chunk starts with the tail of the `JSErrNum` enumeration, covering parser, WebAssembly, proxy, structured clone, debugger, internationalization, regexp, typed object, typed array, Atomics, DOM proxy/window, module, promise, iterator, and async generator message constants. The enum closes with `JSErr_Limit`, and `js::GetErrorMessage(void*, unsigned)` is declared as the formatter lookup API.

`js::AutoStableStringChars` is an RAII-style helper for stabilizing a `JSString` as either Latin-1 or two-byte character data. It stores a rooted string, a union of raw character pointers, optional owned bytes, and a `State` enum. Public APIs initialize from a `JSString`, query encoding, expose `mozilla::Range` views, and optionally transfer ownership to the caller. Private helpers handle inline storage detection and copying/inflation.

`js::ErrorReport` wraps exception report population. It owns or references a `JSErrorReport`, stores rooted JS state (`RootedString`, `RootedObject`), stable string chars, filename/toString byte buffers, and exposes `init`, `report`, and `toStringResult`. It depends on varargs helpers and a telemetry reporting hook.

`js::Scalar::Type` enumerates typed-array and SIMD scalar kinds. Inline helpers `byteSize`, `isSignedIntType`, `isSimdType`, and `scalarByteSize` switch on the scalar type and crash on invalid cases.

Typed-array and ArrayBuffer C APIs include constructors (`JS_NewInt8Array`, `JS_NewArrayBuffer`, `JS_NewSharedArrayBuffer`, `JS_NewDataView`), conversion constructors from JS arrays or buffers, predicates (`JS_IsTypedArrayObject`, `JS_IsArrayBufferObject`, `JS_IsDetachedArrayBufferObject`, `JS_IsDataViewObject`), length/offset/byte-length accessors, raw data accessors guarded by `JS::AutoCheckCannotGC`, detach APIs, and unwrapping helpers in namespace `js`. Inline `js::Get*ArrayLengthAndData` helpers read a reserved slot and object private pointer to return length, sharedness, and native data pointer.

JIT-facing WebIDL call wrappers are declared as `JSJitGetterCallArgs`, `JSJitSetterCallArgs`, and `JSJitMethodCallArgs`, with function pointer typedefs for getter, setter, and method ops. `JSJitInfo` is a compact metadata record containing an op union, proto/inlinable metadata, depth/native op data, and packed bitfields for operation type, alias set, return type, infallibility, movability, slot caching, typed-method status, and slot index. The file asserts its size is exactly one pointer plus two `uint32_t`s. `JSTypedMethodJitInfo` extends this with argument type metadata.

Function and property-id helpers include `FunctionObjectToShadowFunction`, `FunctionObjectIsNative`, `GetFunctionObjectNative`, `FUNCTION_VALUE_TO_JITINFO`, `SET_JITINFO`, `JSID_FROM_BITS`, `NON_INTEGER_ATOM_TO_JSID`, `JSID_IS_ATOM`, `JSID_TO_ATOM`, and `js::IdToValue`. These are low-level bit/layout conversion helpers for JS engine internals.

Script and runtime integration APIs include `ScriptEnvironmentPreparer`, `PrepareScriptEnvironmentAndInvoke`, `SetScriptEnvironmentPreparer`, CTypes activity callbacks plus `AutoCTypesActivityCallback`, `AllocationMetadataBuilder`, `SetAllocationMetadataBuilder`, allocation metadata access, element-adder forwarding, global script execution, with-environment lookup, saved-frame lookup, function error reporting, argument conversion, window proxy class/setup APIs, window/window-proxy predicates and conversions, Intl constructor registration, access validation, and compartment valid-access pointers.

Profiling APIs define `NativeProfiler`, `GCHeapProfiler`, and `MemProfiler`. `MemProfiler` owns runtime/GC heap profiler pointers and static native-profiler state, exposes `start`/`stop`, and inlines sampling/removal/mark/sweep/move hooks guarded by an active-profiler atomic count.

DOM binding string and typed-array helpers include `mozilla::dom::binding_detail::FakeString`, which mimics `nsString` layout and can rebind, share, truncate, void, allocate, and expose itself as an `nsAString`; `TypedArrayObjectStorage`, `TypedArray_base`, `TypedArray`, `ArrayBufferView_base`, concrete typedefs for JS typed-array views and buffers, `TypedArrayCreator`, `TypedArrayRooter`, nullable rooter specialization, and `RootedTypedArray`.

`UnionMember<T>` provides placement-new storage for generated union alternatives. The `ImageBitmapBinding.h` region defines `ImageBitmapFormat`, `ChannelPixelLayoutDataType`, enum value tables, `ToJSValue` overloads, cycle-collection hooks for an image-source union, `ChannelPixelLayout` dictionary methods, and generated union classes for `HTMLImageElementOrHTMLVideoElementOrHTMLCanvasElementOrBlobOrImageDataOrCanvasRenderingContext2DOrImageBitmapOrArrayBufferViewOrArrayBuffer`. Both non-owning and owning variants are present, with `RawSetAs*`, `SetAs*`, `Is*`, `GetAs*`, `TrySetTo*`, `Uninit`, `Destroy*`, `ToJSVal`, and `TraceUnion` APIs.

Proxy and wrapper APIs include `js::BaseProxyHandler`, `ProxyValueArray`, `ProxyDataLayout`, proxy private/extra slot accessors, `ProxyOptions`, `NewProxyObject`, `RenewProxyObject`, `AutoEnterPolicy`, `AutoWaivePolicy`, `WrapperOptions`, `Wrapper`, `CrossCompartmentWrapper`, `OpaqueCrossCompartmentWrapper`, `SecurityWrapper`, and wrapper utility functions such as `UncheckedUnwrap`, `CheckedUnwrap`, `UnwrapOneChecked`, `ReportAccessDenied`, `NukeCrossCompartmentWrapper`, `RemapWrapper`, `RemapAllWrappersForObject`, and `RecomputeWrappers`.

Callback and script-environment support includes `HoldJSObjects`/`DropJSObjects` dispatch helpers, `TaskCategory`, `DispatcherTrait`, `nsIGlobalObject`, JS debugger builder/entry-monitor declarations, `AutoJSAPI`, `AutoEntryScript`, `AutoIncumbentScript`, `AutoNoJSAPI`, `AutoJSContext`, `AutoSafeJSContext`, `AutoSlowOperation`, `nsIScriptContext`, `nsIOffThreadScriptReceiver`, `nsIScriptGlobalObject`, NSPR time functions, XPConnect interfaces, and `nsIArray`.

Window and preferences interfaces include `nsIURI`, DOM window interface stubs, `nsPIDOMWindow<T>` with inner/outer window subclasses, inline window helpers, popup-control RAII, `nsIPrefBranch`, `nsIPrefService`, `nsIPrefBranch2`, `nsIPrefBranchInternal`, and `mozilla::Preferences`. `Preferences` exposes service lifecycle, typed getters/setters, observers/callbacks, var caches, default-pref access, serialization helpers, and static service/root branch state.

XPCOM/XPConnect public APIs include `xpc::Scriptability`, XBL/addon scope helpers, Xray/wrapper predicates, cached wrapper lookup, gray-object and cycle-collector helpers, `XPCStringConvert`, string-to-JS-value conversion overloads, compartment/global/window lookup, memory-report stats extras, script error reporting types (`ErrorBase`, `ErrorNote`, `ErrorReport`), automation detection, JS runtime hooks, `nsJSContext`, JS environment startup/shutdown, `AsyncErrorReporter`, `nsIJSArgArray`, `CallbackObject`, `CallbackObjectHolder`, `RootedCallback`, and `CallbackFunction`.

The final part enters `js/Conversions.h` and libstdc++ internals. JS conversion helpers provide fast paths for `ToBoolean`, `ToNumber`, integer-width conversions, `ToString`, `ToObject`, and double-to-integer bit conversions. The libstdc++ portion includes `std::__uninitialized_*` helpers and starts `std::_Deque_iterator` definitions.

## Control Flow

Most control flow is inline defensive branching around type checks, state checks, and RAII cleanup:

- Scalar helpers switch on `js::Scalar::Type` and either return byte/sign/SIMD metadata or crash on invalid types.
- Typed-array accessors read reserved slots and object private data directly; higher-level `TypedArray_base` lazily computes length/data/sharedness and gates `Data()`/`Length()` to return null/zero for shared-memory arrays unless `AllowShared` APIs are used.
- Generated union setters either reuse the current active arm or call `Uninit()` before placement-constructing the new arm. `Uninit()` switches over `mType` and dispatches to the matching `Destroy*` method.
- Proxy access policy construction calls handler `enter` only when a security policy is present, records enter/leave state, and may report access denial if denied without a pending exception.
- Script/API RAII classes push script-settings stack entries, initialize JS requests/compartments, expose `ReportException`, `StealException`, `PeekException`, and clear pending exceptions, then unwind in destructors.
- `MemProfiler` sample hooks return immediately when no profiler is active, then retrieve a profiler and call the relevant virtual method if present.
- `XPCStringConvert::StringBufferToJSVal` first checks a zone-local cache, then creates a maybe-external JS string, updates cache state only when the external string path succeeds, and reports ownership back via `sharedBuffer`.
- `CallbackObject` constructors optionally capture async stack state, initialize JS heap references, and hold JS objects with the cycle collector. `DropJSObjects` clears JS references before dropping hold registration. `CallbackObjectHolder` packs a WebIDL-vs-XPCOM discriminator bit into a pointer-sized field and releases the current ref in assignment/destruction.
- JS conversion helpers have fast paths for already-typed `JS::Value`s and delegate to slow conversion functions otherwise. Double-to-integer conversion uses bit-level exponent/sign handling.
- Standard-library uninitialized algorithms use try/catch cleanup around placement construction for non-trivial types and delegate to `copy`/`fill` for trivial assignable cases.

## State And Ownership

Important state visible in this chunk includes rooted JS objects/strings (`JS::Rooted*`, `JS::Heap`, `JS::TenuredHeap`, `PersistentRooted*`), raw SpiderMonkey object layout pointers, XPCOM ref-counted members (`nsCOMPtr`, `RefPtr`, `OwningNonNull`), generated union discriminants (`mType`), packed pointer flags in `CallbackObjectHolder`, and global/static service pointers in `Preferences` and `MemProfiler`.

Several structures deliberately mirror external ABI layouts:

- `FakeString` asserts offsets against `nsString` internals.
- `JSJitInfo` relies on strict packing and size assertions.
- Proxy helpers reinterpret `JSObject` memory at fixed offsets.
- Function helpers reinterpret `JSObject`/`JSFunction` as `js::shadow::Function`.
- `nsPIDOMWindow<T>` uses reinterpret casts between templated base, inner, and outer window forms.

Ownership rules are mixed and context-sensitive. Some APIs return raw pointers borrowed from JS engine objects, some transfer ownership via `already_AddRefed`, some hold cycle-collected JS references until explicitly dropped, and some require `JS::AutoCheckCannotGC` to protect raw buffer access. Generated union `RawSetAs*` methods assume the caller knows the current state is safe, whereas `SetAs*` methods destroy the previous arm first.

## Dependencies

This chunk depends on large parts of the Mozilla platform and SpiderMonkey API surface: JS engine core types (`JSContext`, `JSObject`, `JSString`, `JSScript`, `JS::Value`, `Handle`, `MutableHandle`, `Rooted`, `AutoCheckCannotGC`, `AutoIdVector`, `CompartmentOptions`, `Zone`), internal `js::shadow` and proxy classes, XPCOM base types and macros (`nsISupports`, `nsresult`, `nsIID`, `nsCOMPtr`, `RefPtr`, `already_AddRefed`, cycle-collection participants), Gecko DOM types, `mozilla::Maybe`, `Atomic`, `Range`, `UniquePtr`, `MallocSizeOf`, `ErrorResult`, and NSPR time types.

The generated binding code also depends on previous and later chunks for many definitions not visible here, including `DictionaryBase`, `EnumEntry`, `AllTypedArraysBase`, `AllOwningUnionBase`, `NonNull`, `OwningNonNull`, `DOMString`, `ErrorResult`, `nsWrapperCache`, `AutoEnterOOMUnsafeRegion`, `ElementAdder`, `Class`, `JSValueType`, `JSErrorReport`, `JSErrorNotes`, and concrete DOM classes such as `ImageBitmap`, `HTMLImageElement`, and `CanvasRenderingContext2D`.

The tail depends on libstdc++ headers and builtins (`std::iterator_traits`, allocators, `std::_Construct`, `std::_Destroy`, type traits, exception handling, and deque iterator internals), which are pulled into the preprocessed test through Mozilla headers rather than authored in `stylo.hpp`.

## Risks For Bindgen And Consumers

The biggest bindgen risk is volume and C++ feature breadth. This slice combines SpiderMonkey internals, Gecko generated WebIDL classes, XPCOM interfaces, macro-expanded ref-counting/cycle-collection code, packed bitfields, overloaded methods, templates, virtual inheritance-like interface surfaces, placement-new union storage, deleted copy operations, and libstdc++ internals. Any parser limitation around these constructs can affect generated Rust bindings even if the declarations are not directly consumed.

Several APIs expose raw memory or ABI-sensitive layout. `GetObjectPrivate`, reserved-slot reads, proxy data layout casts, shadow function casts, and `JSID_FROM_BITS` assume SpiderMonkey internal representations. Bindings that expose these naively could suggest unsafe direct use from Rust without the same engine invariants.

GC and rooting requirements are prominent. Typed-array raw data access requires no-GC scopes; callback objects must be held/dropped with cycle collection; `CallbackOrNull` exposes gray JS objects to active JS; and string conversion can transfer `nsStringBuffer` ownership to a JS external string. Missing these constraints in generated bindings could produce use-after-free, GC-moving, or ownership bugs.

Generated unions rely on precise active-arm tracking. The distinction between `RawSetAs*` and `SetAs*`, and the obligation to call the correct `Destroy*`, is visible but not enforced by C ABI bindings. Rust consumers would need a safe wrapper or should treat these as opaque.

Ref-counting and XPCOM ownership is easy to misrepresent. Many methods return `already_AddRefed`, many interfaces are pure virtual, and macro-expanded `AddRef`/`Release` implementations appear inline. Incorrect binding generation around ownership or object construction/destruction would be hazardous.

The chunk ends in the middle of standard-library deque definitions. This creates cross-chunk parsing sensitivity: template and namespace scopes continue beyond line 129707, so a chunk-local view cannot prove all standard-library declarations are complete.

## Unresolved Cross-Chunk References

- The opening `JSErrNum` enum begins before line 119873; this chunk only contains its tail and cannot identify the enum declaration start or all earlier constants.
- `jsfriendapi.h` definitions for many declared extern functions, JS engine core types, `JSErrorFormatString`, `JSString`, `JSLinearString`, `JSAutoByteString`, `JSErrorReport`, proxy/window helpers, and `MemProfiler` static members are outside this chunk.
- DOM binding classes referenced by the `ImageBitmap` union are forward-declared here but defined elsewhere.
- Generated owning union methods (`RawSetAs*`, `SetAs*`, `TrySetTo*`, `Destroy*`, `TraceUnion`) are mostly declared but not defined in this chunk.
- `BaseProxyHandler` and wrapper classes expose many virtual methods whose implementations are outside this chunk.
- `AutoJSAPI`, script settings, XPConnect, preferences, `nsJSContext`, and callback setup lifecycle implementations are declared here but resolved elsewhere.
- `BindingUtils.h`, `ToJSValue.h`, and `CycleCollectedJSContext.h` continue after the chunk; the libstdc++ deque iterator definition is incomplete at the chunk boundary.
