# Research: sources/gcc/gcc/go/gofrontend/types.h

## Purpose
`types.h` is the central type-system interface for the GCC Go frontend. It defines the abstract `Type` hierarchy, helper containers for method and field metadata, and the APIs used by parsing, semantic analysis, backend lowering, reflection/type-descriptor generation, hashing/equality synthesis, and interface/method resolution.

## Important APIs/data structures
- `Method`, `Named_method`, `Interface_method`, and `Methods` model concrete and inherited methods, including embedded-field index chains, ambiguity tracking, and generated stub references.
- `Type` is the root abstraction. Its static constructors build all Go type categories, and its query/utility APIs drive identity, assignability, convertibility, reflection names, backend conversion, GC metadata, and type descriptor emission.
- `Typed_identifier` and `Typed_identifier_list` carry parameter/result/field names, types, source locations, and imported escape notes.
- Concrete subclasses cover all Go type families:
  `Error_type`, `Void_type`, `Boolean_type`, `Integer_type`, `Float_type`, `Complex_type`, `String_type`, `Function_type`, `Backend_function_type`, `Pointer_type`, `Nil_type`, `Struct_type`, `Array_type`, `Map_type`, `Channel_type`, `Interface_type`, `Named_type`, and `Forward_declaration_type`.
- Runtime type-kind constants at the top of the file must match libgo/runtime layouts and drive reflection/type-descriptor encoding.
- Caches and canonicalization tables inside `Type` include:
  `type_btypes`, `type_descriptor_vars`, `gc_symbol_vars`, `gc_gcbits_vars`, `pointer_types`, and per-type synthesized hash/equality tables.
- `Type_context` packages expected-type information for expression typing.

## Control flow
- Frontend code constructs types through `Type::make_*` factories and then normalizes/inspects them through `base()`, `forwarded()`, `unalias()`, and the `*_type()` classification accessors.
- Semantic checks flow through virtual `do_verify`, `do_has_pointer`, comparability/reflexivity hooks, and static relations like `are_identical`, `are_assignable`, and `are_convertible`.
- Method resolution flows through `find_field_or_method`, `bind_field_or_method`, `finalize_methods`, `add_*_methods_for_type`, ambiguity checks, and stub generation for promoted/interface/direct-interface cases.
- Backend lowering flows through `get_backend`, placeholder creation, `finish_backend`, and named-type dependency management so recursive types can be lowered without infinite recursion.
- Reflection/runtime support flows through `type_descriptor_pointer`, `gc_symbol_pointer`, `needs_gcprog`, `gc_ptrmask_var`, `reflection`, and helper constructors for uncommon types, methods, and runtime descriptors.
- Composite types recurse into children via `do_traverse`, enabling validation and transformation passes to walk the type graph uniformly.

## Dependencies
- Includes `go-linemap.h` for `Location` handling and `escape.h` for imported escape tags.
- Heavily coupled to frontend IR classes declared here or forward-declared here: `Expression`, `Call_expression`, `Named_object`, `Function`, `Bindings`, `Package`, `Gogo`, `Export`, `Import`, and traversal infrastructure.
- Backend-facing APIs depend on `Btype`, `Bexpression`, `Bvariable`, and `Backend_name`.
- Several comments explicitly tie layout/descriptor behavior to libgo runtime contracts.

## Integration points
- `unsafe.cc` uses `Type::make_pointer_type`, `make_void_type`, `lookup_integer_type`, and function-type builders to install the builtin `unsafe` package surface.
- `wb.cc` relies on type predicates such as `has_pointer`, `in_heap`, `points_to`, `struct_type`, `is_slice_type`, `is_direct_iface_type`, and `are_identical` when deciding and constructing write barriers.
- Parser, importer/exporter, escape analysis, runtime lowering, reflection support, and map/hash/equality code all consume this interface as the canonical type API.
- Named/interface method tables and backend descriptor caches make this header a stateful rendezvous point between semantic analysis and code generation.

## Risks
- The file owns a very large amount of cross-cutting compiler state; regressions here can silently affect identity, method sets, backend layout, reflection descriptors, and GC metadata simultaneously.
- Recursive named, interface, and forward-declared types are explicitly guarded with multiple `seen_` flags and placeholders, which indicates high risk of infinite recursion or partial-state bugs if invariants drift.
- Runtime type-kind constants and map/runtime-related layout assumptions must stay synchronized with libgo. A mismatch would produce ABI or reflection corruption rather than localized compile errors.
- Method promotion/stub generation is subtle: ambiguity, pointer-vs-value receiver handling, and embedded interface inheritance are all encoded in this interface.

## Test/build signals
- The header exposes build-critical hooks for export/import, backend lowering, reflection string generation, C header emission, and synthesized equality/hash functions, so failures typically surface as broad frontend or libgo build breakage rather than isolated unit tests.
- Comments call out synchronization requirements with libgo runtime headers and map/runtime implementation files, which are strong build-time compatibility signals.
- Large amounts of functionality are declared but implemented elsewhere, so successful compilation of dependent frontend units is a primary validation signal for changes here.
