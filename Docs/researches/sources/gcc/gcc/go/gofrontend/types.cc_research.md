# Research: sources/gcc/gcc/go/gofrontend/types.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0bb91c84a15c_0001: lines 1-9542
- chunk_85f246ea1303_0002: lines 9543-13251

## Synthesized Findings

### chunk_0bb91c84a15c_0001 lines 1-9542

# Chunk Research: chunk_0bb91c84a15c_0001

Source path: `sources/gcc/gcc/go/gofrontend/types.cc`
Line range: 1-9542

## Scope

This chunk covers the beginning of the Go frontend type implementation through the start of `Interface_type::is_identical`. It includes the core `Type` dispatch layer, basic scalar type singletons and registries, function/pointer/nil/call-multiple-result types, struct fields and structs, arrays and slices, maps, channels, and the first interface-method finalization routines. The file continues past this chunk, so later interface behavior and any subsequent type families are cross-chunk dependencies.

## APIs and Responsibilities

The central API is `Type`, implemented as a classification-dispatched base class. Visible methods normalize type identity (`base`, `forwarded`, `unalias`, `named_type`, `is_undefined`), classify types (`is_basic_type`, `is_abstract`, `is_error_type`, `is_slice_type`, `points_to`), traverse nested type/expression structure, and decide language relations such as identical, binary-compatible, comparable, assignable, and convertible types.

Backend integration is concentrated in `Type::get_backend`, `get_btype_without_hash`, `get_backend_placeholder`, and `finish_backend`. Unnamed non-error types are interned through `Type::type_btypes` so identical Go types map to one backend type. Named and forward-declared types bypass that hash. Placeholder construction supports recursive function, pointer, struct, array/slice, and interface shapes before named type conversion completes.

Runtime type descriptor generation is also rooted in `Type`. This chunk defines `_type`/descriptor struct layout constructors, descriptor variables, runtime kind flags, `plain_type_descriptor`, `type_descriptor_constructor`, uncommon type/method table constructors, and per-kind descriptor builders for boolean, numeric, string, function, pointer, struct, array/slice, map, and channel types. These layouts are explicitly coupled to libgo runtime and reflect definitions.

Hash/equality support is generated through `hash_function`, `equal_function`, `build_hash_function`, `build_equal_function`, and type-specific writers. Identity-comparable standard sizes use runtime helpers such as `runtime.memhash*` and `runtime.memequal*`; irregular sizes or non-identity-comparable structs/arrays get compiler-generated package functions. Struct and array subclasses provide custom loop/body emitters.

GC metadata support includes `gc_symbol_pointer`, `make_gc_symbol_var`, `needs_gcprog`, `gc_ptrmask_var`, helper class `Ptrmask`, and helper class `GCProg`. These build small pointer bitmaps or compact GC programs, coalesce identical ptrmasks by synthesized symbol names, and use backend size/align/ptrdata queries to describe pointer-bearing memory.

Basic scalar APIs create and look up predeclared and abstract types: `make_boolean_type`, `make_named_bool_type`, integer/float/complex named registries, abstract integer/character/float/complex singletons, byte/rune aliases, `make_string_type`, `make_named_string_type`, `make_void_type`, and `make_error_type`. Abstract numeric types are rejected at backend conversion and are intended for constant typing.

Function type APIs include signature formatting, traversal, redeclaration validation, identity comparison, method-hash calculation, backend function type creation, Go function value representation, function descriptor construction, reflection/export/import, and copies that remove or transform receivers. Multiple-result backend structs are cached so identical result lists can share backend struct types.

Pointer, nil, sink, and call-multiple-result implementations provide special-case semantics. Pointer types are cached by pointee in `Type::pointer_types`; unresolved placeholder pointer/function types are tracked in `Type::placeholder_pointers` and finalized by `finish_pointer_types`. `unsafe.Pointer` is represented as pointer-to-void in several paths. Sink and call-multiple-result are internal error/sentinel types.

Struct APIs cover field name derivation for anonymous fields, hidden/unexported-name checks, embedded builtin detection, struct verification, pointer/comparability/reflexivity/key-update/hash-panic/in-heap queries, field lookup through embedded structs, method finalization and method tables for unnamed structs, backend field conversion with zero-sized trailing padding, descriptor generation including tags and offset/anonymous bit packing, generated hash/equality functions, reflection/export/import, C header eligibility, and C header field emission.

Array/slice APIs cover constant length extraction and validation, identity rules, traversal of element and length expression, pointer/comparability checks, generated hash/equality loops, backend representations for fixed arrays versus slice structs, cached backend length expression generation, value pointer/length/capacity expressions, export/import, descriptor types for arrays and slices, descriptor literals, reflection strings, and `Type::make_array_type`.

Map APIs cover shared zero-value storage for large values, map algorithm selection, backend zero-value creation, message/traversal/verification/identity/hash methods, runtime `hmap` pointer backend type, map descriptor generation including key/value/bucket/hasher/size/flag fields, bucket/hmap/hiter helper struct construction, reflection/export/import, and `Type::make_map_type`.

Channel APIs cover direction-sensitive formatting, notinheap verification, hash/identity, shared backend `__go_channel*` representation, channel descriptor generation, reflection with parentheses for nested receive-only channels, export/import syntax, select-case runtime struct creation, and `Type::make_channel_type`.

Interface APIs begin here with method list accessors, method count, message formatting, traversal, and `finalize_methods`. Finalization sorts parse methods, expands embedded interfaces, detects duplicate methods, embedded non-interfaces, direct recursion, and inherited interface loops through a `seen` stack, and stores a sorted `all_methods_`. This chunk also includes `find_method`, `method_index`, `is_unexported_method`, and the opening of `is_identical`.

## Control Flow

Most operations follow a classification switch in `Type` and then delegate to subtype virtual or subtype-specific helpers. Normalization generally happens before semantic checks: forward declarations are skipped, aliases are optionally ignored, and named types are kept distinct unless assignment/conversion rules inspect their underlying types.

Type relation checks are layered. `are_identical` handles null/error/forward/sink/named/classification checks first, then dispatches to subtype identity. `are_compatible_for_binop` accepts identical types, abstract constants with concrete compatible types, and nil with pointer-like/container/function/interface types. `are_compatible_for_comparison` first requires assignability in either direction, then separates ordered comparisons from equality, rejecting slice/map/function equality except against nil and recursively checking struct/array comparability. `are_assignable` handles undefined and non-value cases, blank identifier, identical types, identical underlying types with at least one unnamed side, interface implementation, bidirectional-to-directional channel assignment, nil assignment, and abstract numeric constants. `are_convertible` starts from assignability, then adds pointer/notinheap safety, underlying identity ignoring tags, unnamed pointer conversions, numeric/complex conversions, string/slice conversions, slice-to-pointer-to-array conversions, and `unsafe.Pointer`/`uintptr` conversions.

Backend conversion is two-phase for recursive shapes. During named type conversion, `get_backend_placeholder` creates placeholder pointer/function types or incomplete but size-correct aggregate forms. Once named types are converted, `finish_backend` fills pointer/function placeholders and forces component conversion for aggregate placeholders. `finish_pointer_types` sweeps leftover pointer/function placeholders that arose from lowering-only helper types.

Descriptor generation first ensures a `Bvariable` exists, including cross-package references for descriptors defined elsewhere, then translates a frontend composite literal initializer to a backend constant initializer. Descriptor constructors compute size, ptrdata, method hash, tflag, alignment, kind bits, equal function, gcdata, reflection string, uncommon method info, and pointer-to-this descriptor. Per-kind descriptor functions wrap this base `_type` payload with kind-specific fields.

GC metadata construction chooses a ptrmask or GC program based on pointer-data words. `Ptrmask::set_from` recursively walks pointer-bearing fields/elements and marks pointer slots. `GCProg::set_from` emits equivalent data but compresses large repeated array descriptions with repeat instructions. Both depend on backend-computed field alignment and size, so malformed or unresolved types flow into `saw_errors` assertions or conservative false/null returns.

Generated hash/equality functions are emitted as frontend statement trees. `Type::write_hash_function` and `Type::write_equal_function` start a package function, call identity or subtype-specific writers, then run type determination, lowering, ordering, shortcut removal, and descriptor generation. Struct writers iterate fields and skip blank/sink fields; array writers emit `for range` loops over elements.

## State and Caches

Visible static/global state includes:

- `Type::type_btypes`: interns unnamed type backend representations and tracks placeholder status.
- `Type::type_descriptor_vars`: coalesces unnamed type descriptor variables.
- `Type::named_builtin_types`: tracks synthetic runtime descriptor helper named types that must be verified/converted.
- `Type::type_hash_functions_table` and `Type::type_equal_functions_table`: cache generated type-specific hash/equality functions.
- `Type::gc_symbol_vars` and `Type::gc_gcbits_vars`: coalesce GC program or ptrmask variables.
- `Type::pointer_types` and `Type::placeholder_pointers`: cache pointer types and later finalize placeholder backends.
- `named_bool_type` and `named_string_type`: predeclared named type globals.
- `Integer_type::named_integer_types`, `Float_type::named_float_types`, `Complex_type::named_complex_types`: predeclared scalar registries.
- `Struct_type::identical_structs` and `Struct_type::struct_method_tables`: share method sets/tables for identical unnamed structs.
- `Map_type::zero_value`, `zero_value_size`, `zero_value_align`: shared zero storage for map values too large for normal runtime fast paths.

Per-instance mutable state is also important. `Type` stores `classification_`, `btype_`, `type_descriptor_var_`, and `gc_symbol_var_`. Array types cache `blength_`. Structs cache method tables and flags such as generated incomparability, padding, and results-struct status. Maps cache derived bucket/hmap/hiter helper types. Interfaces transition from `parse_methods_` to finalized `all_methods_` under `methods_are_finalized_`.

## Dependencies

This chunk depends on frontend headers and subsystems from `go-system.h`, `go-c.h`, `gogo.h`, `go-diagnostics.h`, `go-encode-id.h`, `go-sha1.h`, `operator.h`, `expressions.h`, `statements.h`, `export.h`, `import.h`, `backend.h`, and `types.h`.

The implementation is tightly coupled to the `Gogo` coordinator for package naming, hidden-name packing, symbol naming, global lookups, method finalization helpers, function emission queues, backend access, and runtime descriptor registration.

It constructs many `Expression`, `Statement`, `Block`, `Typed_identifier_list`, `Named_object`, `Named_type`, `Variable`, `Translate_context`, and backend `Btype`/`Bvariable`/`Bexpression` values. Correctness depends on frontend type determination and lowering passes being run after generated statement/expression construction.

Runtime ABI dependencies are explicit. Descriptor layouts must match `libgo/go/runtime/type.go`, map bucket/hmap/hiter structures and constants must match `libgo/go/runtime/map.go`, select-case layout must match `libgo/go/runtime/select.go`, channel backend references `libgo/runtime/channel.h`, GC program format references `libgo/go/runtime/mbitmap.go`, type kind/channel direction bits reference runtime headers, and memhash/memequal helper names and alignments must match `libgo/go/runtime/alg.go`.

The code also depends on GMP-style `mpz_t` operations through `Numeric_constant` for array lengths and size computations, and on the Go SHA1 helper for stable short GC ptrmask symbol names.

## Risks and Edge Cases

Descriptor and runtime helper structs are hand-copied from libgo runtime definitions. Any runtime layout, flag, kind, map, channel, select, or GC-program format change must be mirrored here or reflection, map operations, interface calls, or garbage collection can break silently.

Backend placeholder logic is delicate. Calling `get_backend` versus `get_backend_placeholder` at the wrong phase can force recursive type completion too early or leave unresolved placeholders. `finish_pointer_types` exists specifically because lowering-created pointer types may otherwise never be finished.

Type identity and assignability intentionally treat aliases, named types, tags, embedded interfaces, nil, abstract constants, generated incomparable aggregates, and sink/call-multiple sentinel types differently depending on flags and call site. Reusing these APIs with incorrect comparison flags can change language semantics or error messages.

GC ptrdata computation uses backend layout and assumes field/element size and alignment calculations match the runtime view. The alternate `descriptor_ptrdata` path for GC programs exists because repeated array encodings can describe more pointer data than backend ptrdata; this is a subtle runtime verification dependency.

Struct field lookup through anonymous embedded fields recurses through nested structs, tracks named types to avoid cycles, and returns ambiguity by nulling the result at equal depths. It explicitly does not report ambiguity itself, so callers must handle that distinction.

Generated hash/equality functions rely on global-scope versus queued emission ordering. Calling them after `specific_type_functions_are_written` is treated as an error path. Named equality may be declared in another package when the type descriptor is external, whereas hash functions are always local.

Map bucket construction manually pads fields so the overflow pointer is at the runtime-assumed offset. The code asserts `offset + ptr_size == size`; backend layout changes or target alignment differences are high-risk here.

Array length handling has multiple numeric conversion paths and error cases. Negative, non-constant, non-integer, overflowing, or unknown lengths become diagnostics or backend error expressions; `[ ... ]` sentinel lengths are treated as non-real arrays in comparability.

Several APIs assume prior finalization or conversion and assert otherwise, including interface method access, method index lookup, basic type descriptor access for named-only scalar types, and reflection of error/basic abstract types. These are valid internal invariants but fragile under new call paths.

## Unresolved Cross-Chunk References

`Interface_type::is_identical` starts at the end of this chunk and is truncated immediately after selecting `methods` and `tmethods`. The rest of interface identity comparison, interface assignability/implementation checks, backend/interface descriptor construction, method tables for interfaces, export/import, reflection, and factory routines are expected in later lines.

Several `Type` methods called in this chunk are declared or implemented outside the visible range, including method-set finalization helpers, interface method table construction, `append_message_name`, `append_reflection`, `finalize_methods`, `method_function`, `has_pointer`, `compare_is_identity`, `is_comparable`, `is_reflexive`, `needs_key_update`, `hash_might_panic`, `in_heap`, `is_unsafe_pointer_type`, and notinheap/named-type-specific operations. Their behavior is inferred only from call sites here.

Named-type and forward-declaration behavior is heavily referenced but not implemented in this chunk. Methods such as `Named_type::named_base`, `real_type`, `convert`, `verify`, `methods`, `hash_for_method`, `named_type_is_comparable`, `reflection`, `location`, `is_alias`, `is_builtin`, `named_object`, and `Forward_declaration_type::real_type/is_defined/name` must be reviewed in later chunks or other files.

Backend helper functions for interfaces are only forward-declared in this chunk: `get_backend_interface_fields` is declared at the top but its implementation is not visible here. Interface backend completion calls `finish_backend_methods`, also outside the chunk.

The chunk uses import/export protocols for every visible type family, but only the local string formats are visible. The surrounding `Import` and `Export` readers/writers, expression import/export, and package-level versioning/error recovery are external dependencies.

The source file continues beyond line 9542, so no final per-file conclusions should be drawn from this chunk alone.


### chunk_85f246ea1303_0002 lines 9543-13251

# Chunk Research: chunk_85f246ea1303_0002

Source path: `sources/gcc/gcc/go/gofrontend/types.cc`
Line range: 9543-13251

## Scope

This chunk covers the tail of `Interface_type` identity comparison and then the runtime/backend/export/import logic for interfaces, the `Method`/`Named_method`/`Interface_method` and `Methods` helpers, most of `Named_type` method/backend/verification behavior, generic method promotion and stub-building helpers on `Type`, field-or-method binding and lookup, `Forward_declaration_type`, and `Typed_identifier_list` utilities.

The chunk begins mid-function at the sorted-method comparison inside `Interface_type::is_identical`; the setup of `methods`, `tmethods`, flags, and interface method finalization is outside this chunk.

## APIs and Responsibilities

### Interface type operations

- `Interface_type::assume_identical` checks a stack-threaded `Assume_identical` list to break recursive interface identity comparisons.
- `Interface_type::is_compatible_for_assign` validates whether one non-identical interface type has every method required by another, producing missing-method or incompatible-method diagnostics.
- `Interface_type::do_hash_for_method` hashes interface method names only, intentionally omitting method type hashes to avoid recursive interface cycles.
- `Interface_type::implements_interface` checks whether a named or struct type, or pointer to one, implements all finalized interface methods. It distinguishes pointer receivers, ambiguous methods, incompatible signatures, `//go:nointerface`, pointer-to-interface misuse, and "type has no methods" cases.
- `Interface_type::get_backend_empty_interface_type` lazily creates a shared two-field backend struct for empty interfaces: `__type_descriptor` and `__object`.
- `Interface_type::get_backend_methods` builds and caches the non-empty interface method-table pointer type. The generated struct starts with `__type_descriptor`, followed by sorted method function slots whose first backend parameter is an added `void*` receiver.
- `Interface_type::get_backend_methods_placeholder` creates or reuses a backend placeholder pointer type for recursive interface method-table references.
- `get_backend_interface_fields` is a file-local helper for the two backend fields of a non-empty interface value: `__methods` and `__object`.
- `Interface_type::do_get_backend` returns the shared empty-interface backend type or constructs a placeholder struct for non-empty interfaces and fills it via `get_backend_interface_fields`.
- `Interface_type::finish_backend_methods` forces backend conversion of method types, then resolves the method-table placeholder.
- `Interface_type::make_interface_type_descriptor_type` lazily constructs the runtime descriptor named type `InterfaceType` with embedded base type descriptor data and a slice of `imethod` entries.
- `Interface_type::do_type_descriptor` builds an interface type descriptor composite literal, including method names, optional hidden package paths, and type descriptors for method function types.
- `Interface_type::do_reflection`, `do_export`, and `do_import` serialize interface type information for reflection strings and export/import data. Import treats embedded interfaces as method entries named `"?"` and rebuilds variadic method types by representing varargs as slice parameters.
- `Type::make_interface_type` and `Type::make_empty_interface_type` construct interface instances; the empty interface constructor immediately finalizes methods.

### Method wrapper helpers

- `Method::bind_method` delegates binding to the dynamic method implementation unless a generated stub object has already been attached.
- `Method::named_object` returns the stub object after finalization, or delegates to the concrete method object.
- `Named_method::do_type`, `do_receiver_location`, `do_bind_method`, and `do_nointerface` adapt `Named_object` function/function-declaration data to the `Method` interface. Promoted methods that do not need stubs can request a first-argument receiver cast.
- `Interface_method::do_bind_method` binds an interface method by producing an interface field reference expression.
- `Methods::insert` stores methods by name, preferring shallower promotion depth and marking same-depth conflicts as ambiguous.
- `Methods::count` returns only unambiguous methods.

### Named type operations

- Simple identity/name APIs include `Named_type::name`, `do_message_name`, `named_base`, `is_named_error_type`, and `named_type_is_comparable`. Several use `seen_` guards to tolerate invalid recursive definitions.
- Method attachment APIs (`add_method`, `add_method_declaration`, `add_existing_method`) reject aliases and allocate `local_methods_` lazily.
- Alias-aware lookup APIs (`find_local_method`, `local_methods`, `is_unexported_local_method`, `has_any_methods`, `methods`, `method_function`, `interface_method_table`, `append_reflection_type_name`) forward to the aliased named or struct type while using `seen_alias_` to avoid alias cycles.
- `Named_type::finalize_methods` validates that pointer or interface receiver types do not define local methods, normalizes receiver aliases back to the canonical named type, then delegates method collection and stub generation to `Type::finalize_methods`.
- `Find_type_use` traverses a named type's underlying type to detect invalid recursive non-pointer containment and records backend conversion dependencies for named array/struct dependencies.
- `Find_alias` detects invalid recursive aliases, including recursive embedded-interface aliases.
- `Named_type::do_verify` runs recursive alias/type checks and detects local methods that redeclare struct field names.
- Heap/comparison/key behavior (`do_has_pointer`, `do_compare_is_identity`, `do_is_reflexive`, `do_needs_key_update`, `do_in_heap`) delegates to the underlying type with recursion guards and respects `in_heap_`.
- `Named_type::do_hash_for_method` hashes the named type name and, for non-builtin exported names when a `Gogo` is available, includes the package path so runtime type hashes distinguish packages.
- `Named_type::convert`, `create_placeholder`, and `do_get_backend` handle two-phase backend conversion for named types. They create placeholders for recursive structs, arrays, slices, interfaces, functions, and pointers; convert dependencies first; then complete placeholder structs/arrays/pointers and force nested backend completion.
- `Named_type::do_type_descriptor`, `do_reflection`, `import_named_type`, `do_export`, and `Type::make_named_type` handle descriptor construction, reflection naming, old export-format import, export of underlying type plus local methods, and allocation.

### Generic method and selector helpers

- `Type::finalize_methods` builds a complete `Methods` map for a named or struct type, including promoted methods, then creates regular stubs and direct-interface stubs as needed.
- `Type::add_methods_for_type`, `add_local_methods_for_type`, `add_embedded_methods_for_type`, and `add_interface_methods_for_type` implement Go method promotion through anonymous fields and embedded interface fields. They track depth, pointer embedding, required receiver adjustment stubs, and visited named types.
- `Type::build_stub_methods` emits wrapper functions for promoted methods requiring field dereferences or receiver adaptation. For non-current packages it emits declarations only.
- `Type::build_direct_iface_stub_methods` emits special wrappers for direct-interface representation: value methods on direct-interface types and pointer methods on not-in-heap types.
- `Type::build_one_stub_method`, `build_one_iface_stub_method`, and `add_return_from_results` construct the wrapper bodies by binding receivers, forwarding parameters, preserving varargs, and returning zero/one/multiple call results.
- `Type::apply_field_indexes` applies promoted-method field-index chains in reverse, inserting dereferences where the current receiver type is a pointer to a struct.
- `Type::method_expects_pointer` tests whether a method receiver type is a pointer.
- `Type::method_function` retrieves an unambiguous method from a `Methods` map.
- `Type::interface_method_table` caches and returns an address expression for the method table of a concrete type/interface pair.
- `Type::bind_field_or_method` is the expression-building selector entry point for this chunk. It handles pointer-to-pointer dereference probing, finds fields/methods, builds field references or bound methods, inserts address-of for pointer receiver calls, and emits selector diagnostics.
- `Type::find_field_or_method` performs selector discovery through named types, interfaces, structs, and anonymous fields, including ambiguity-depth tracking and pointer receiver availability.
- `Type::is_unexported_field_or_method` recurses through named, interface, and anonymous struct fields to improve undefined-selector diagnostics when the real issue is package visibility.

### Forward declarations and typed identifier lists

- `Forward_declaration_type` wraps unresolved or declared-but-undefined type names. It resolves through `Named_object`, reports undefined/wrong-kind uses once via `warned_`, forwards methods to the declaration object, delegates traversal/reflection/descriptors/backend to the real type when defined, and otherwise emits error or empty-struct backend representations.
- `Type::make_forward_declaration` constructs forward declarations.
- `Typed_identifier_list::sort_by_name` sorts by unpacked hidden names; `traverse` visits every entry type; `copy` shallow-copies entries with names, type pointers, and locations.

## Control Flow

Interface identity comparison in the opening lines uses `assume_identical_` as a temporary stack node around a pairwise method comparison. The guard is installed before recursively comparing method types and restored afterward.

Interface implementation checks flow from coarse classification to per-method validation. `implements_interface` strips aliases, decides whether to look at a named type, struct type, or pointer target, rejects types without methods, then iterates required interface methods. Each method check validates existence, function type identity while ignoring receivers, receiver pointer compatibility, and `nointerface` metadata.

Interface backend construction has a placeholder-first flow. Empty interfaces use a shared static struct. Non-empty interfaces create `interface_btype_` as a placeholder struct, request method-table backend types, then fill the struct fields. Method tables themselves use `Interface_type::bmethods_map` so identical interface types share backend method-table types and recursive references can be resolved after placeholders are created.

Named type backend conversion is also two-phase. `convert` creates a placeholder, verifies the type so dependencies are known, recursively converts dependencies, and then fills the placeholder based on the underlying base classification. `do_get_backend` later either returns placeholders during the conversion pass or, after conversion, forces completion of nested fields/elements/methods and resolves pointer/function placeholders while preventing circular backend pointer structures.

Method finalization starts in `Type::finalize_methods`: allocate a method map, collect local/promoted/interface methods, drop an empty map, then build regular and direct-interface stubs. Collection recurses through anonymous fields using depth and `seen` tracking. Insertion chooses shallower methods and records ambiguity at equal depth. Stub emission builds synthetic function types, declares or defines wrapper functions depending on package ownership, then attaches the stub object to the `Method`.

Selector binding splits discovery from expression construction. `bind_field_or_method` first computes whether a pointer receiver can be used, then calls `find_field_or_method`. On success, it rebuilds either a field reference, interface method reference, or bound method call target. On failure, it prioritizes diagnostics for ambiguous selectors, pointer-receiver-only methods, empty interfaces, pointer-to-interface selectors, non-field-bearing values, unexported members, and undefined members.

Forward declarations resolve lazily. Most operations call `is_defined`/`real_type`; undefined use reports once and generally returns error types or error expressions. Method declarations against an unresolved name first turn unknown names into type declarations, preserving methods until the type is defined.

## State and Data Structures

- `Interface_type` state touched here: `parse_methods_`, `all_methods_`, `location_`, `package_`, `interface_btype_`, `bmethods_`, mutable `assume_identical_`, `methods_are_finalized_`, and `bmethods_is_placeholder_`.
- Static interface caches: `empty_interface_type` inside `get_backend_empty_interface_type`, `Interface_type::bmethods_map`, and the static descriptor type in `make_interface_type_descriptor_type`.
- `Methods` owns a name-to-`Method*` map. Equal-depth collisions mutate the existing method to ambiguous; shallower methods replace deeper ones.
- `Named_type` state touched here: `named_object_`, `in_function_`, `in_function_index_`, `type_`, `local_methods_`, `all_methods_`, interface method-table caches, `location_`, `named_btype_`, `dependencies_`, alias/visibility/error/heap/conversion/verification flags, and recursion guards `seen_`, `seen_in_compare_is_identity_`, `seen_in_get_backend_`, `seen_alias_`.
- `Method::Field_indexes` chains represent paths through anonymous struct fields for promoted methods and are consumed in reverse by `apply_field_indexes`.
- `Forward_declaration_type` tracks a resolved `Named_object*` and mutable `warned_` state to avoid repeated diagnostics.

## Dependencies

This chunk depends heavily on:

- `Gogo` for package paths, hidden-name packing/unpacking, stub names, function construction, lookup, statements, backend access, and package-level conversion state.
- `Backend`/`Btype`/`Bexpression` APIs for placeholder structs, arrays, pointers, named types, circular pointer types, and backend field vectors.
- `Expression`, `Call_expression`, `Statement`, and `Expression_list` factories for descriptors, bound/interface method references, field references, calls, returns, unary address/deref operations, and errors.
- `Named_object`, `Function`, `Function_type`, function declarations, `Bindings`, `Package`, `Import`, and `Export` for methods and serialization.
- `Struct_type`, `Struct_field`, and `Struct_field_list` for field lookup, promoted method traversal, backend struct fields, and unexported-field diagnostics.
- Earlier `Type` services outside this chunk: `base`, `unalias`, `points_to`, `deref`, `are_identical`, `are_compatible_for_comparison`, `traverse`, `get_backend`, `get_btype_without_hash`, descriptor constructors, direct-interface detection, heap/comparison helpers, and hidden runtime type-kind constants.

## Risks and Edge Cases

- The chunk uses several manual recursion guards (`assume_identical_`, `seen_`, `seen_alias_`, `seen_in_get_backend_`, `seen_in_compare_is_identity_`). Missing restoration on new early returns would cause later queries to produce false recursion results; current paths generally restore before return except where traversal exits by design.
- `Interface_type::get_backend_methods` assumes `all_methods_` exists and is sorted. Calling it before method finalization or on an empty interface would be invalid.
- Interface method backend layout adds an implicit `void*` receiver to method function slots. Any change to method-table construction must stay consistent with runtime interface-call lowering and method table literal construction elsewhere.
- `Type::interface_method_table` selects `is_pointer ? method_tables : pointer_tables`, which is counterintuitive relative to parameter names and should be checked against callers before changing.
- `Named_type::finalize_methods` deletes `local_methods_` after reporting invalid pointer/interface receiver types. Later code must tolerate missing local methods after errors.
- `Type::add_embedded_methods_for_type` allocates `Method::Field_indexes` chains and transfers `Method*` entries from a temporary `Methods` map into the destination map. Ownership is implicit and deletion only happens on failed insertion, so changes here can easily introduce leaks or double deletes.
- Stub generation uses static counters for synthetic receiver/parameter names. This is deterministic only within a process traversal order and is not inherently thread-safe.
- Direct-interface stubs depend on `is_direct_iface_type()` and `in_heap()` decisions from outside this chunk; changing those helpers affects method table ABI and wrapper selection.
- `bind_field_or_method` has special pointer-to-pointer probing and deliberately refuses some implicit dereferences with targeted diagnostics. Selector semantics are sensitive to Go spec details around named pointer types, embedded fields, and pointer receiver methods.
- `Find_type_use` skips pointer-like components but treats arrays and structs as conversion dependencies. Incorrect skip/dependency classification can break recursive type validation or backend layout ordering.
- Forward declarations use an empty struct backend for an undefined type if no warning has been emitted yet. That preserves backend progress after errors but can hide size/layout assumptions if called on an unresolved type too early.

## Unresolved Cross-Chunk References

- The beginning of `Interface_type::is_identical`, plus `Interface_type::methods`, `method_count`, `find_method`, `method_index`, `finalize_methods`, `is_unexported_method`, `do_message_name`, `do_traverse`, and `do_mangled_name` are outside this chunk and are required to fully understand interface method normalization and sorting.
- Runtime type descriptor helpers (`Type::type_descriptor_constructor`, `named_type_descriptor`, `methods_constructor`, `method_constructor`, GC metadata construction, and runtime type-kind definitions) are earlier in `types.cc`.
- Struct backend helpers such as `get_backend_struct_fields`, `get_backend_slice_fields`, and `Struct_type::field_reference`, `method_function`, `interface_method_table`, `finish_backend_fields`, and unexported-field checks are outside this chunk.
- Concrete `Method` class fields and most virtual methods are declared in `types.h`; destructor/ownership behavior is not visible in this chunk.
- Import/export token grammar and version handling live in `import.cc`, `export.cc`, and related headers.
- Expression lowering for `make_interface_mtable_ref`, `make_bound_method`, `make_interface_field_reference`, nil checks, call results, and backend lowering is outside this file slice.
- `Gogo::finalize_methods`, `write_specific_type_functions`, named type conversion scheduling, and backend conversion pass ordering are external callers that determine when the APIs in this chunk are valid.

