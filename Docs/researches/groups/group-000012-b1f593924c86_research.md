## `sources/babeltrace/src/cpp-common/bt2/component-class-dev.hpp`
- Purpose: CRTP-based developer API for defining C++ source/filter/sink component classes and message iterators, then registering them as libbabeltrace2 component classes.
- Important symbols: `UserComponent` provides `_mLogger`, `_selfComp()`, `_createTraceClass()`, `_createClockClass()`, and metadata defaults `description`/`help`. `UserSourceComponent`, `UserFilterComponent`, and `UserSinkComponent` define default hook surface for `_query`, `_getSupportedMipVersions`, port-connected callbacks, sink `consume()`, and port helpers. `UserMessageIterator` wraps iterator hooks plus message factory helpers and seek support.
- Dependencies: depends directly on the C++ wrapper layer (`component-class.hpp`, `self-component-port.hpp`, `private-query-executor.hpp`, `exc.hpp`) plus bridge glue in `internal/comp-cls-bridge.hpp`; uses `fmt` for log tags and `glib` for `G_UNLIKELY`.
- Integration role: this is the main adapter from user-authored C++ components to the C ABI. `internal::create{Source,Filter,Sink}CompCls()` creates the underlying C component/message-iterator classes, installs bridge callbacks, and `createComponentClass<UserComponentT>()` returns wrapper objects consumable by `Graph`.
- Risks: contracts are mostly implicit and template-based, so missing required members on `UserComponentT` or iterator types fail late and noisily at compile time. `UserMessageIterator::next()` intentionally delays throwing if messages were already produced, which preserves downstream delivery but complicates error timing and thread-error ownership. Visible type issue: `UserFilterComponent::_addInputPort(const CStringView, DataT&)` returns `_OutputPorts::Port` instead of `_InputPorts::Port`.
- Study notes: read the file in two passes: first the user-facing CRTP hooks, then the `internal` bridge creation helpers. The most nontrivial runtime behavior is the delayed-error path in `UserMessageIterator::next()`.

## `sources/babeltrace/src/cpp-common/bt2/component-class.hpp`
- Purpose: thin borrowed/shared wrappers for libbabeltrace2 component class objects, with generic and source/filter/sink-specific views.
- Important symbols: `ComponentClassType`, `CommonComponentClass`, `CommonSourceComponentClass`, `CommonFilterComponentClass`, `CommonSinkComponentClass`, and `Shared` aliases backed by `SharedObject`.
- Dependencies: uses `BorrowedObject`, `SharedObject`, `CStringView`, and the `bt_component_class_*` C API.
- Integration role: provides the stable wrapper types used by graph construction, error reporting, and component-class creation code. The specific wrappers mostly add typed ref management and conversions back to the generic `ComponentClass`.
- Risks: these are borrowed wrappers by default, so lifetime safety depends on the underlying lib object unless callers promote to `shared()`. Most operations are simple casts through the C API, so mistakes here would affect many higher-level wrappers.
- Study notes: the file is mostly type plumbing. The generic class exposes introspection (`isSource()`, `name()`, `description()`, `help()`), while the specific classes are mostly typed entry points.

## `sources/babeltrace/src/cpp-common/bt2/component-port.hpp`
- Purpose: const-side wrappers for components and their input/output ports, including reusable port-container iteration and lookup.
- Important symbols: `ConstComponent`, `ConstSourceComponent`, `ConstFilterComponent`, `ConstSinkComponent`, `ConstComponentPorts<...>`, and `ConstPort<...>`.
- Dependencies: built on `BorrowedObject`, `BorrowedObjectIterator`, `OptionalBorrowedObject`, `SharedObject`, `CStringView`, and the component/port portions of the C API.
- Integration role: used by graph connection (`ConstOutputPort`/`ConstInputPort`), component callbacks, and general introspection of connected graph topology.
- Risks: `operator[](index)` wrappers do not bounds-check. Name lookup correctly returns `OptionalBorrowedObject`, but borrowed semantics still require the parent component to remain alive. Visible code issue: `ConstPortRefFuncs` calls `ConstPortSpec<LibObjT>::port(...)`, while the shown specializations define `asPort(...)`; as shown, that does not line up.
- Study notes: `ConstComponentPortsSpec` is the real dispatch table; all per-component port behavior is routed through those specializations.

## `sources/babeltrace/src/cpp-common/bt2/error.hpp`
- Purpose: C++ wrapper layer around libbabeltrace2 thread-local errors and structured error causes.
- Important symbols: `ErrorCauseActorType`, `ConstErrorCause` plus actor-specific subclasses, `UniqueConstError`, `ConstErrorIterator`, `takeCurrentThreadError()`, and `moveErrorToCurrentThread()`.
- Dependencies: relies on `BorrowedObject`, `ComponentClassType` from `component-class.hpp`, `CStringView`, `std::unique_ptr`, and the `bt_error*`/`bt_error_cause*` C APIs.
- Integration role: complements the exception-based API used throughout the wrapper layer. Catching `bt2::Error`/`MemoryError` is expected to be followed by taking the current thread error and inspecting its causes through this file’s types.
- Risks: downcasts to actor-specific cause wrappers are only assertion-guarded. Ownership is subtle: `UniqueConstError` assumes exclusive responsibility for a `bt_current_thread_take_error()` result and can be desynchronized if raw C ownership APIs are used manually. Visible API mismatch: `ConstMessageIteratorErrorCause::componentOutputPortName()` returns `bt_error_cause_message_iterator_actor_get_component_name(...)`, duplicating `componentName()`.
- Study notes: the iterator/proxy types are just convenience over `error[i]`. The important mental model is “exception type signals failure category; thread-local error carries detailed causes”.

## `sources/babeltrace/src/cpp-common/bt2/exc.hpp`
- Purpose: namespace-local exception vocabulary for the bt2 wrapper layer.
- Important symbols: aliases `Error`, `OverflowError`, `MemoryError`, `TryAgain`, and custom `UnknownObject`.
- Dependencies: almost entirely delegates to `cpp-common/bt2c/exc.hpp`.
- Integration role: all higher-level wrapper headers throw these types when mapping libbabeltrace2 status codes or default query behavior.
- Risks: `UnknownObject` carries no payload, so diagnostics must come from surrounding context or thread-local error state.
- Study notes: this file is intentionally minimal; it standardizes exception names so the rest of the wrapper layer can read naturally.

## `sources/babeltrace/src/cpp-common/bt2/field-class.hpp`
- Purpose: the main schema/metadata wrapper hierarchy for libbabeltrace2 field classes, covering primitive, container, selector-driven, enumeration, blob, and variant/option forms.
- Important symbols: `FieldClassType`, `CommonFieldClass` with `isX()`/`asX()`/`userAttributes()`/`graphMipVersion()`, and many specialized wrappers such as `CommonBitArrayFieldClass`, `CommonIntegerFieldClass`, enumeration mapping wrappers, `CommonStructureFieldClass`, array/blob wrappers, option wrappers, and variant wrappers.
- Dependencies: extensive use of `BorrowedObject`, `BorrowedObjectIterator`, `OptionalBorrowedObject`, `SharedObject`, `CStringView`, `ConstFieldPath`, `ConstFieldLocation`, integer range sets, values, and `internal/utils.hpp` type-selection helpers.
- Integration role: this is the schema-definition and schema-introspection layer that higher-level trace/event/field code builds on. It also exposes builder-style mutation methods for mutable field-class handles.
- Risks: very template-dense and heavily reliant on debug assertions for type correctness; incorrect `asX()` usage can become a release-build footgun. Many mutators only treat memory exhaustion as recoverable and assert other statuses away. Visible correctness issue: `CommonEnumerationFieldClass` copy constructor and assignment operator recurse into themselves instead of delegating to the base wrapper implementation.
- Study notes: the base class gives the uniform API; every specialized class mostly adds one family’s C API. For selector-aware classes, note the distinction between older structural `FieldPath` and newer named `FieldLocation`.

## `sources/babeltrace/src/cpp-common/bt2/field-location.hpp`
- Purpose: immutable wrapper for `bt_field_location`, representing a named path rooted at a packet/event scope.
- Important symbols: `ConstFieldLocation`, `ConstFieldLocation::Scope`, `rootScope()`, `length()`, and indexed item access.
- Dependencies: `BorrowedObject`, `SharedObject`, `CStringView`, and the field-location C API.
- Integration role: used by field-class wrappers that reference other fields by location, such as dynamic-length arrays/blobs and selector-driven options/variants.
- Risks: borrowed-only, no iterator helper, and returned strings depend on the underlying lib object lifetime.
- Study notes: this type is simpler than `FieldPath`: it is scope + ordered string items, not a mixed item-kind traversal structure.

## `sources/babeltrace/src/cpp-common/bt2/field-path.hpp`
- Purpose: immutable wrapper for `bt_field_path` and its heterogeneous path items.
- Important symbols: `FieldPathItemType`, `ConstFieldPathItem`, `ConstIndexFieldPathItem`, `FieldPathScope` via `WISE_ENUM_CLASS`, and `ConstFieldPath` with iterator support.
- Dependencies: `BorrowedObject`, `BorrowedObjectIterator`, `SharedObject`, `wise_enum`, and the field-path C API.
- Integration role: used by schema types that need structural references to other fields, especially selector and length relationships in `field-class.hpp`.
- Risks: callers must check item type before `asIndex()`. Macro-generated enum machinery adds a vendor dependency and some indirection when reading the code.
- Study notes: `CurrentArrayElement` and `CurrentOptionContent` are the interesting cases; they indicate this path format is for semantic traversal, not just a list of names.

## `sources/babeltrace/src/cpp-common/bt2/field.hpp`
- Purpose: runtime value wrapper hierarchy for `bt_field`, mirroring the field-class families and exposing typed get/set operations.
- Important symbols: `CommonField` with `classType()`, `cls()`, `isX()`, and `asX()`; typed wrappers for bool, bit array, integer, enumeration, real, string, blob, structure, array, option, and variant fields; `Labels` helper; `RawValueProxy` integration for scalar dereference syntax.
- Dependencies: depends directly on `field-class.hpp`, `BorrowedObject`, `OptionalBorrowedObject`, `bt2s::span`, `CStringView`, and `raw-value-proxy.hpp`.
- Integration role: this is the data-access companion to `field-class.hpp`. Component and iterator code can inspect or populate actual field values while still consulting the schema via `cls()`.
- Risks: many methods rely on the schema-derived type being correct and only assert in debug builds. Index/member access is unchecked. Variable-size mutations (`StringField`, dynamic blobs/arrays) can throw `MemoryError`. Option/variant state management is manual and must stay consistent with selector semantics from the field class.
- Study notes: a useful reading path is `CommonField` first, then one scalar wrapper, then one container wrapper, then option/variant handling. The wrapper pattern is very consistent across families.

## `sources/babeltrace/src/cpp-common/bt2/graph.hpp`
- Purpose: RAII-style wrapper for creating and running a libbabeltrace2 graph, adding components, and connecting ports.
- Important symbols: `Graph::create(mipVersion)`, overloaded `addComponent(...)` for source/filter/sink classes and for `UserComponentT`, `connectPorts()`, `runOnce()`, `run()`, and the private `_addComponent(...)` helper.
- Dependencies: uses the component-class wrappers, component-class developer API (`createComponentClass<UserComponentT>()`), component-port wrappers, value wrappers, and exceptions.
- Integration role: this is the execution/orchestration layer that ties together component classes, init data, params, logging levels, and runtime graph stepping.
- Risks: the forwarding overloads take `InitDataT&& initData` and pass `&initData` through to the C API; this assumes initialization consumes the pointed-to object synchronously and does not retain it. Returned component wrappers are borrowed from the graph, so lifetime follows the graph unless reffed. Status handling is narrow and assumes only the documented error classes appear.
- Study notes: the high-level path for user-defined components is `Graph::addComponent<UserComponentT>()` -> `createComponentClass<UserComponentT>()` -> C graph add API.

## `sources/babeltrace/src/cpp-common/bt2/identity-view.hpp`
- Purpose: tiny non-owning view type for comparing identities expressed as namespace/name/UID triples.
- Important symbols: `IdentityView`, accessors `nameSpace()`, `name()`, `uid()`, and equality/inequality operators.
- Dependencies: only includes `CStringView`, though the equality operator also uses `equalOrBothNull()`, whose declaration is not visible in this subset.
- Integration role: likely a shared utility for identity comparison without owning storage or introducing heavier wrappers.
- Risks: equality is intentionally strict: if either side lacks `name` or `uid`, the comparison is always false. The hidden dependency on `equalOrBothNull()` means this header’s standalone readability is low.
- Study notes: namespace is optional in the comparison, but `name` and `uid` are mandatory for any match.

## `sources/babeltrace/src/cpp-common/bt2/integer-range-set.hpp`
- Purpose: signed/unsigned integer range-set wrappers with creation, equality, mutation, indexing, and iteration.
- Important symbols: `CommonIntegerRangeSet`, internal `CommonIntegerRangeSetSpec` specializations, `UnsignedIntegerRangeSet`, `ConstUnsignedIntegerRangeSet`, `SignedIntegerRangeSet`, and `ConstSignedIntegerRangeSet`.
- Dependencies: uses `BorrowedObject`, `BorrowedObjectIterator`, `SharedObject`, `integer-range.hpp`, `exc.hpp`, and `internal/utils.hpp`.
- Integration role: shared low-level building block for bit-array flags, enumeration mappings, selector ranges, and MIP-version range reporting.
- Risks: visible issue in `asConst()`: it returns `_ConstLibObjT {*this}`, but `_ConstLibObjT` is the raw lib type, not the wrapper type. As elsewhere, `addRange()` only maps memory exhaustion and borrowed iteration assumes stable backing lifetime.
- Study notes: most behavior is centralized in the `_Spec` specialization table, so the public API is deliberately uniform across signed and unsigned range sets.
