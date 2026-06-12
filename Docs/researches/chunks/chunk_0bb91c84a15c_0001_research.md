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
