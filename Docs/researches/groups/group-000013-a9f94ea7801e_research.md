## `sources/babeltrace/src/cpp-common/bt2/integer-range.hpp`
- Purpose: thin const-only C++ wrapper over libbabeltrace2 signed/unsigned integer range objects, exposing `lower()`, `upper()`, and equality.
- Important symbols: `internal::ConstIntegerRangeSpec` specializations for `const bt_integer_range_unsigned` and `const bt_integer_range_signed`; `ConstIntegerRange<LibObjT>`; aliases `ConstUnsignedIntegerRange` and `ConstSignedIntegerRange`.
- Dependencies/integration: depends on `BorrowedObject` and raw C API getters/comparators; used as a typed borrowed view rather than an owner.
- Risks/study notes: template is only meaningful for the two specialized lib types; `Value` falls back to `std::int64_t` for any other `LibObjT`, so misuse is mostly caught later by missing `ConstIntegerRangeSpec` specialization.

## `sources/babeltrace/src/cpp-common/bt2/internal/comp-cls-bridge.hpp`
- Purpose: adapter layer from C plugin/component/message-iterator callbacks to user-defined C++ classes, converting exceptions into Babeltrace status codes.
- Important symbols: `CompClsBridge`, `CompClsBridgeWithInputPorts`, `CompClsBridgeWithOutputPorts`, `SrcCompClsBridge`, `FltCompClsBridge`, `SinkCompClsBridge`, `MsgIterClsBridge`; log helpers `unhandledExcLogStr()` and `unhandledExcLogTag()`.
- Dependencies/integration: central bridge for `plugin-dev.hpp`; depends on self-component wrappers, query executor wrappers, integer range sets, logging, values, and message-array/message-iterator wrappers. It stores user objects via `selfComp.data(*comp)` / `selfMsgIter.data(*msgIter)`.
- Risks/study notes: uses raw `new`/`delete` and unchecked `data<T>()` casting, so stored type/lifetime must match exactly; unknown exceptions are reduced to warning logs and generic error statuses; user component/message iterator classes must conform to the expected constructor/static-method/member-method shape implied by each bridge method.

## `sources/babeltrace/src/cpp-common/bt2/internal/utils.hpp`
- Purpose: small internal utilities for wrapper creation and const/non-const dependent type selection.
- Important symbols: `validateCreatedObjPtr()` throws `MemoryError` on null creation results; `DepType` and aliases `DepUserAttrs`, `DepFc`, `DepPacket`, `DepStream`; forward declaration of `TypeDescr`.
- Dependencies/integration: heavily reused by higher-level wrappers like `trace-ir.hpp` and `message.hpp` to map mutable vs const wrapper return types.
- Risks/study notes: `TypeDescr` is only declared here; every wrapper family relying on `AddConst`/`RemoveConst` must provide explicit specializations elsewhere.

## `sources/babeltrace/src/cpp-common/bt2/logging.hpp`
- Purpose: C++ enum facade for Babeltrace logging levels.
- Important symbols: `enum class LoggingLevel` mapping directly to `BT_LOGGING_LEVEL_*`; guarded by `BT_DIAG_PUSH/POP` and `BT_DIAG_IGNORE_SHADOW`.
- Dependencies/integration: used by query/component wrappers and bridge code instead of raw C enums.
- Risks/study notes: purely a value-mapping header; ABI relevance is that enum constants intentionally mirror C API numeric values.

## `sources/babeltrace/src/cpp-common/bt2/message-array.hpp`
- Purpose: RAII owner for `bt_message_array_const`, covering both “existing filled array” and “empty array to populate” callback patterns.
- Important symbols: `ConstMessageArray`, `ConstMessageArrayIterator`, `wrapExisting()`, `wrapEmpty()`, `append()`, `release()`, iterator support, destructor calling `_putMsgRefs()`.
- Dependencies/integration: depends on `ConstMessage`, `bt_message_put_ref`, and is used by `MessageIterator::next()` and `MsgIterClsBridge::next()`.
- Risks/study notes: ownership semantics are the main point; wrapping the same raw array twice would double-put refs. `_reset()` clears only length/capacity, not `_mLibArrayPtr`, so moved-from/released objects still retain a stale pointer and destructor calls `_putMsgRefs()` with `_mLen == 0`; that likely works in intended cases but is a subtle lifetime/UB-sensitive area. Constructor asserts `capacity > 0`, so zero-capacity arrays are unsupported in debug builds.

## `sources/babeltrace/src/cpp-common/bt2/message-iterator.hpp`
- Purpose: borrowed/shared wrapper around `bt_message_iterator`, translating C statuses into C++ return values or exceptions.
- Important symbols: `internal::MessageIteratorRefFuncs`, `MessageIterator::Shared`, `next()`, seek capability/movement methods, `component()`, `canSeekForward()`, `shared()`.
- Dependencies/integration: uses `ConstMessageArray`, `ConstComponent`, `SharedObject`, and exception types from `exc.hpp`; consumer-side counterpart to `SelfMessageIterator`.
- Risks/study notes: `next()` returns `std::optional<ConstMessageArray>` where presence also transfers message ownership; unexpected C enum values abort via `bt_common_abort()`, so the wrapper assumes C API exhaustiveness.

## `sources/babeltrace/src/cpp-common/bt2/message.hpp`
- Purpose: large typed wrapper family for Babeltrace messages, including base message classification and per-message-type accessors/mutators.
- Important symbols: `WISE_ENUM_CLASS(MessageType, ...)`; `CommonMessage`; specialized wrappers for stream begin/end, packet begin/end, event, discarded events/packets, and message-iterator inactivity; shared types via `SharedMessage`.
- Dependencies/integration: depends on `BorrowedObject`, `SharedObject`, `OptionalBorrowedObject`, `clock-snapshot.hpp`, and `trace-ir.hpp`; message-type wrappers expose related stream/packet/event objects and clock snapshots.
- Risks/study notes: `asStreamBeginning()`, `asEvent()`, etc. do not perform runtime validation beyond debug assertions inside derived constructors, so wrong downcasts are only caught in debug builds. Availability semantics differ by message kind: some clock snapshots are optional, others are assumed present. `count()` on discarded messages encodes “value available?” as `std::optional<std::uint64_t>` and ignores any richer error distinction from the C API.

## `sources/babeltrace/src/cpp-common/bt2/mip.hpp`
- Purpose: one-function convenience header for maximal MIP version lookup.
- Important symbols: `getMaximalMipVersion()`.
- Dependencies/integration: direct wrapper over `bt_get_maximal_mip_version()`.
- Risks/study notes: no policy or caching here; purely forwards the library value.

## `sources/babeltrace/src/cpp-common/bt2/optional-borrowed-object.hpp`
- Purpose: nullable borrowed-wrapper container with pointer-sized storage and optional-like API.
- Important symbols: `OptionalBorrowedObject<ObjT>`, `object()`, `operator*`, `operator->`, `hasObject()`, `reset()`, conversion constructors from other wrappers/optional wrappers.
- Dependencies/integration: foundational utility used throughout the wrapper layer for nullable borrowed returns.
- Risks/study notes: two assignment templates appear malformed: `template <typename OtherObjT> OptionalBorrowedObject& operator=(const ObjT obj)` and `template <typename OtherObjT> OptionalBorrowedObject& operator=(const OptionalBorrowedObject<ObjT> optObj)` use non-deduced `OtherObjT` and the wrong parameter types, so the intended cross-type assignments likely do not work. Also, the `hasObject()` doc comment contradicts the implementation; code returns true when a pointer exists.

## `sources/babeltrace/src/cpp-common/bt2/plugin-dev.hpp`
- Purpose: macro layer for registering C++ plugin component classes and associated message iterator callbacks with Babeltrace’s C plugin macros.
- Important symbols: `BT_CPP_PLUGIN_SOURCE_COMPONENT_CLASS_WITH_ID`, `BT_CPP_PLUGIN_FILTER_COMPONENT_CLASS_WITH_ID`, `BT_CPP_PLUGIN_SINK_COMPONENT_CLASS_WITH_ID`, plus `_AUTO`-style shorthand macros without explicit IDs.
- Dependencies/integration: hard-wired to `internal/comp-cls-bridge.hpp`; expects a user component class and, for source/filter, a nested `MessageIterator` type.
- Risks/study notes: macro expansion hides a large implicit interface contract, so compile errors can be opaque; registration order and exact method availability are fixed by macro bodies.

## `sources/babeltrace/src/cpp-common/bt2/plugin-load.hpp`
- Purpose: exception-throwing wrappers for plugin discovery/loading from name, file, or directory.
- Important symbols: `findPlugin()`, `findAllPluginsFromFile()`, `findAllPluginsFromDir()`.
- Dependencies/integration: uses `CStringView`, `ConstPlugin`, `ConstPluginSet`, and wrapper exceptions; returns shared wrappers that adopt library-owned refs without incrementing.
- Risks/study notes: “not found” is modeled as an empty shared wrapper, while load/memory failures throw; unexpected status values still abort through `bt_common_abort()`.

## `sources/babeltrace/src/cpp-common/bt2/plugin-set.hpp`
- Purpose: borrowed/shared wrapper for a `bt_plugin_set` with iteration and indexed access.
- Important symbols: `ConstPluginSet`, `internal::PluginSetRefFuncs`, `length()`, iterator typedef, `operator[]`.
- Dependencies/integration: composes `BorrowedObjectIterator`, `ConstPlugin`, `OptionalBorrowedObject`, and `SharedObject`; consumed by plugin-loading helpers.
- Risks/study notes: index access is optional, reflecting that the C API may return null; iteration is borrowed-only, so set lifetime must outlive iterated plugin wrappers.

## `sources/babeltrace/src/cpp-common/bt2/plugin.hpp`
- Purpose: wrappers for plugins and their source/filter/sink component-class collections.
- Important symbols: `ConstPluginComponentClasses<...>`, internal function-spec structs for source/filter/sink component classes, `ConstPlugin`, nested `Version`, and accessors like `sourceComponentClasses()`.
- Dependencies/integration: relies on `component-class.hpp`, `BorrowedObjectIterator`, `CStringView`, `OptionalBorrowedObject`, and `SharedObject`; used after plugin discovery.
- Risks/study notes: collection typedefs are misspelled as `SourceComponementClasses`/`FilterComponementClasses`/`SinkComponementClasses`, which is harmless ABI-wise but noisy for API consumers. Name lookup returns optional wrappers, while index lookup assumes valid indices.

## `sources/babeltrace/src/cpp-common/bt2/private-query-executor.hpp`
- Purpose: borrowed wrapper over `bt_private_query_executor` for component-side query handlers.
- Important symbols: `PrivateQueryExecutor::loggingLevel()` and `isInterrupted()`.
- Dependencies/integration: converts the private executor to a const public executor internally to reuse query-executor C API calls; used by `CompClsBridge::query`.
- Risks/study notes: minimal surface area; interruption and logging-level inspection are read-only convenience methods.

## `sources/babeltrace/src/cpp-common/bt2/query-executor.hpp`
- Purpose: mutable/const query executor wrapper, including factory helpers that bind a component class, object name, params, and optional method data.
- Important symbols: `CommonQueryExecutor<LibObjT>`, `QueryExecutor`, `ConstQueryExecutor`, `internal::QueryExecutorRefFuncs`, static `create(...)`, `query()`.
- Dependencies/integration: depends on component-class wrappers, values, `CStringView`, `SharedObject`, `OptionalBorrowedObject`; bridges consumer-side query execution to plugin-side `query()` handlers.
- Risks/study notes: `query()` is intentionally unavailable on `ConstQueryExecutor` via `static_assert`. `_create()` passes `queryData` through `const_cast<void *>`, so caller-owned method data must outlive executor use and match the plugin query method’s expected type.

## `sources/babeltrace/src/cpp-common/bt2/raw-value-proxy.hpp`
- Purpose: tiny proxy to expose “property-like” assignment/read syntax for wrappers with `value()` getter/setter methods.
- Important symbols: `RawValueProxy<ObjT>`, assignment operator, conversion operator to raw value type.
- Dependencies/integration: only depends on `ObjT::Value` and `ObjT::value(...)`; intended as a syntactic helper inside other wrappers.
- Risks/study notes: no validation or ownership logic here; semantics are entirely delegated to the wrapped object’s `value()` methods.

## `sources/babeltrace/src/cpp-common/bt2/self-component-class.hpp`
- Purpose: borrowed wrapper for `bt_self_component_class` and the source/filter/sink-specific self component class pointers.
- Important symbols: `SelfComponentClass`, overloads from `bt_self_component_class_source/filter/sink*`, metadata accessors `name()`, `description()`, `help()`.
- Dependencies/integration: used in bridge code and plugin developer APIs when component-class callbacks need self introspection.
- Risks/study notes: conversion is one-way to the common self component class; the class only exposes metadata, not registration/mutation behavior.

## `sources/babeltrace/src/cpp-common/bt2/self-component-port.hpp`
- Purpose: large self-component wrapper layer covering components, typed port collections, specific source/filter/sink behaviors, and self-port introspection.
- Important symbols: `SelfComponent`, `SelfSourceComponent`, `SelfFilterComponent`, `SelfSinkComponent`, `SelfComponentPorts`, `SelfComponentPort`, `SelfComponentInputPort`, `SelfComponentOutputPort`; internal specs for port counts/lookups and self-port conversion.
- Dependencies/integration: depends on component/port/message-iterator wrappers, logging, and trace/clock creation; this is the operational API used by plugin implementations and bridge callbacks.
- Risks/study notes: `data<T>()` and `data(T&)` are unchecked `void*` casts/storage and therefore type/lifetime sensitive. `SelfComponentPorts::operator[]` returns a concrete `Port`, not an optional wrapper, even for name lookups that may fail in C, so null-wrapping is possible if callers do not validate upstream. `front()`/`back()` assume non-empty port sets.

## `sources/babeltrace/src/cpp-common/bt2/self-message-iterator-configuration.hpp`
- Purpose: borrowed wrapper for configuring self message iterators during initialization.
- Important symbols: `SelfMessageIteratorConfiguration`, `canSeekForward(bool)`.
- Dependencies/integration: used by `MsgIterClsBridge::init` to hand configuration control to user-defined message iterator constructors.
- Risks/study notes: currently exposes only forward-seek capability; API is intentionally narrow.

## `sources/babeltrace/src/cpp-common/bt2/self-message-iterator.hpp`
- Purpose: self-side message iterator wrapper for upstream iterator creation, interruption checks, attached component/port access, user data, and message object creation.
- Important symbols: `SelfMessageIterator`, `createMessageIterator(...)`, `component()`, `port()`, `isInterrupted()`, `graphMipVersion()`, `data()`, and a large set of `create*Message(...)` factories.
- Dependencies/integration: depends on `MessageIterator`, self-component ports, message wrappers, and trace IR types such as `ConstStream`, `ConstPacket`, `ConstEventClass`, `ConstClockClass`.
- Risks/study notes: nearly every create method treats null returns as memory errors only; if the C API had richer failure modes, they are not surfaced here. One overload, `createDiscardedEventsMessage(const ConstStream stream)`, is non-`const` while adjacent factory methods are `const`, which looks inconsistent.

## `sources/babeltrace/src/cpp-common/bt2/shared-object.hpp`
- Purpose: generic refcount-owning wrapper for borrowed-object wrappers, analogous to a small intrusive smart pointer.
- Important symbols: `SharedObject<ObjT, LibObjT, RefFuncsT>`, factories `createWithoutRef()` and `createWithRef()`, copy/move/generic cross-type conversions, `reset()`, `release()`.
- Dependencies/integration: relies on `OptionalBorrowedObject` plus per-type `RefFuncsT`; this is the ownership backbone used across messages, trace IR, plugins, query executors, and iterators.
- Risks/study notes: correctness depends on pairing the right `RefFuncsT` with the wrapped lib type. `release()` intentionally transfers the owned reference without decrementing; after move/reset/release, dereference operators are unsafe. Cross-type copy/move only works when the wrapped borrowed wrapper types are constructible from each other and share the same refcount funcs.

## `sources/babeltrace/src/cpp-common/bt2/trace-ir.hpp`
- Purpose: major wrapper layer for visible trace IR objects: events, packets, streams, traces, event classes, stream classes, and trace classes, with mutable/const specializations unified through templates.
- Important symbols: internal `*Spec` traits per lib type, refcount func structs, and wrapper families `CommonEvent`, `CommonPacket`, `CommonStream`, `CommonTrace`, `CommonEventClass`, `CommonStreamClass`, `CommonTraceClass`; visible enums include `EventClassLogLevel`.
- Dependencies/integration: depends on field/clock/value/location wrappers, `SharedObject`, `OptionalBorrowedObject`, and `internal::DepType` aliases. It is the core object model used by message wrappers, self-component APIs, and plugin-side trace construction.
- Risks/study notes: the file makes heavy use of `static_assert(!std::is_const_v<LibObjT>)` to block mutation on const wrappers, and often treats null returns as `MemoryError` via `validateCreatedObjPtr()`. Many setters only special-case memory errors and otherwise assume success or assert, so unexpected C statuses may abort instead of surfacing richer diagnostics. Returned borrowed subobjects always depend on parent lifetime, and optionality varies carefully by concept: packet/context/user-attributes/clock-class presence is explicit in some places and assumed in others.

## `sources/babeltrace/src/cpp-common/bt2/type-traits.hpp`
- Purpose: user-facing const/non-const wrapper type traits built on internal wrapper-family descriptors.
- Important symbols: `AddConst`, `AddConstT`, `RemoveConst`, `RemoveConstT`.
- Dependencies/integration: depends on `internal::TypeDescr` specializations declared in individual wrapper headers such as `message.hpp` and `trace-ir.hpp`.
- Risks/study notes: trait coverage is only as complete as the available `TypeDescr` specializations; unsupported wrapper types fail at compile time rather than degrading gracefully.
