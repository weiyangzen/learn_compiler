# Research: sources/gcc/gcc/go/gofrontend/names.cc

## Purpose
`names.cc` defines how the gccgo frontend turns Go functions, methods, variables, types, descriptors, GC metadata, and helper artifacts into backend-visible symbol names. It also documents the naming scheme in detail, including the underscore encoding conventions used to keep emitted assembler names ASCII-safe and link-stable while preserving enough structure for debugging and demangling.

## Important APIs and Data Structures
- `Gogo::function_backend_name`, `global_var_backend_name`, and `function_descriptor_backend_name` build externally visible names for functions, methods, globals, and descriptors.
- Helper name constructors generate special synthetic symbols: `stub_method_name`, `hash_function_name`, `equal_function_name`, `thunk_name`, `init_function_name`, `nested_function_name`, `sink_function_name`, `redefined_function_name`, `recover_thunk_name`, `gc_root_name`, `initializer_name`, `map_zero_value_name`, `get_init_fn_name`, and `dummy_init_fn_name`.
- `Type::backend_name` is the main type-to-symbol entry point. It dispatches either to direct top-level named-type handling or to virtual `do_mangled_name` implementations on specific `Type` subclasses.
- Type subclasses such as `Integer_type`, `Float_type`, `Complex_type`, `Function_type`, `Pointer_type`, `Struct_type`, `Array_type`, `Map_type`, `Channel_type`, `Interface_type`, `Named_type`, and `Forward_declaration_type` each encode themselves into a readable but backend-safe mangled form.
- `Named_type::append_symbol_type_name` carries the tricky logic for aliases, types declared inside functions, receiver-qualified local types, and per-function type indices.
- `Gogo::type_descriptor_backend_name`, `type_descriptor_list_symbol`, `typelists_symbol`, `gc_symbol_name`, `ptrmask_symbol_name`, and `interface_method_table_name` generate the special runtime/type metadata symbols consumed by the backend and runtime.
- `Gogo::special_name_pos` and `Gogo::is_digits` recognize reserved `..suffix` forms that should remain unencoded.
- `Backend_name` is the assembling data structure that separates logical components, optional raw-assembler names, prefixes/suffixes, and the `is_non_identifier_` bit that decides whether the debugger-facing name can remain human-readable or must fall back to encoded form.

## Control Flow
Most user-visible name generation starts in a `Gogo::*_backend_name` helper. These functions pick the package or receiver prefix, inspect whether the source-level name carries a special `..suffix`, unpack hidden names where necessary, and fill a `Backend_name` object with components rather than producing a flat string immediately.

Type naming takes a two-stage route. `Type::backend_name` first checks for the common fast path of top-level named, non-builtin types, which can use a cleaner `pkgpath.name` form. Otherwise it calls the dynamic `do_mangled_name` implementation on the concrete type node, producing a symbolic textual representation such as `struct{...}`, `map[...]...`, `func(...)`, or `*T`, and marks whether the result contains non-identifier characters.

Special runtime names branch further. Type descriptors distinguish named types, pointers to named types, unnamed composite types, and the special `unsafe.Pointer` runtime symbol. GC metadata either derives from type descriptors (`..g`) or from a ptrmask base32 symbol. Interface method tables combine encoded interface and concrete type names with `imt..` or `pimt..` prefixes.

Final emission is delayed until `Backend_name::name`, `asm_name`, or `optional_asm_name` is called. At that point components are joined with dots, identifier pieces are encoded via `go_encode_id`, and the debugger-visible name may receive a `g.` prefix if any component required a non-identifier representation.

## Dependencies
- `gogo.h` supplies `Gogo`, `Backend_name`, package metadata, and helper utilities such as hidden-name packing/unpacking.
- `go-encode-id.h` provides `go_encode_id` and `go_id_needs_encoding`, which are central to assembler-safe emission.
- `types.h` defines the large `Type` hierarchy and type queries used throughout the file.
- `expressions.h` is needed for array length constants and related expression/value queries.
- Runtime integration is implicit in reserved symbol spellings such as `__go_init_main`, `unsafe.Pointer..d`, `go..typelists`, `go..zerovalue`, `imt..`, and `gcbits..`.

## Integration Points
- Backend emission code depends on these helpers to produce stable linker symbols for all Go declarations and compiler-generated support objects.
- The runtime and linker expect exact spellings for init entry points, type descriptors, GC metadata symbols, interface method tables, and `unsafe.Pointer` descriptors.
- Debug info generation uses `Backend_name::name()` as the user-visible form and `optional_asm_name()` when the encoded assembler spelling differs.
- Hidden-name packing from earlier frontend stages is reversed here through `Gogo::unpack_hidden_name`, so this file is a boundary between internal frontend naming and emitted symbol naming.
- Type mangling here must stay consistent with other components that refer to the same type symbols, especially descriptor generation, method naming, and interface conversion tables.

## Risks
- The scheme is intentionally ad hoc but highly coupled: changing any special suffix like `..f`, `..d`, `..hash`, `..eq`, `..r`, `..import`, `..funcNN`, or `..thunkNN` can break runtime lookup, debugger interpretation, or cross-object linking.
- Alias and in-function named-type handling is recursion-sensitive. `Named_type::append_symbol_type_name` and alias expansion rely on `seen_alias_` guards; mistakes here can cause infinite recursion or silently collapsed distinct types.
- Function-local named types and receiver-qualified nested contexts depend on synthesized prefixes and indices. Instability in those counters or enclosing-function selection would break reproducible symbol names.
- `Backend_name::name()` and `asm_name()` intentionally diverge when non-identifier characters appear. Consumers that assume these are always identical may emit wrong debug or linkage metadata.
- The extensive documentation comment is effectively normative. If implementation changes are made without updating the prose, future maintainers may preserve the wrong contract.

## Test and Build Signals
- The file is pure frontend/backend glue and does not define standalone tests, but it exposes many deterministic string-producing functions that are natural candidates for golden tests.
- The implementation uses `go_assert` and `go_unreachable` around impossible type cases, package assumptions, and name-shape invariants, indicating reliance on internal consistency rather than defensive recovery.
- Build success depends on the surrounding type system, hidden-name machinery, and identifier encoder; breakages in those components would surface quickly here as compile errors or symbol mismatches.
- Good regression coverage would need to validate named vs unnamed type descriptors, method names for embedded/unexported cases, nested functions, alias types, interface method tables, and the special runtime spellings documented at the top of the file.
