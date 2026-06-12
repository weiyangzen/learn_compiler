# Chunk Research: chunk_b8a3e6d0158f_0003

Source path: `sources/gcc/gcc/go/gofrontend/expressions.cc`  
Line range: 18108-22035

## Scope And Role

This chunk covers the tail end of Go frontend expression implementation in `expressions.cc`. It starts with composite literal key construction and then implements most of `Composite_literal_expression`: type resolution, keyed struct rewriting, array length inference for `[...]`, type checking, lowering to struct/array/slice/map construction expressions, duplicate literal key detection, copying, dumping, and helper predicates for composite literals.

After composite literals, the chunk contains expression helpers for type assertions, heap allocation, channel receive expressions, type descriptor and GC metadata expressions, type and slice information extraction, slice value construction, interface field/method-table expressions, struct field offset expressions, label-address expressions, conditional and compound expressions, backend expression wrappers, expression import parsing, `Expression_list` utilities, and most of `Numeric_constant`.

The visible code sits at the boundary between frontend semantic analysis and backend lowering. It frequently rewrites high-level Go AST expressions into lower-level frontend expression nodes or backend `Bexpression` constructors, while preserving language-level checks and diagnostics.

## APIs And Entry Points

- Composite literal factories and classifiers: `Expression::make_composite_literal_key`, `Expression::make_composite_literal`, `Expression::is_composite_literal`, and `Expression::is_nonconstant_composite_literal`.
- `Composite_literal_expression` operations: `do_traverse`, `do_determine_type`, `do_type`, `resolve_struct_keys`, `resolve_array_length`, `do_check_types`, `do_lower`, `lower_struct`, `lower_array`, `make_array`, `lower_map`, `do_copy`, and `do_dump_expression`.
- Generic expression predicates: `Expression::is_variable`, `Expression::is_local_variable`, `Expression::is_multi_eval_safe`, and `Expression::named_constant`.
- Type assertion support: `Type_guard_expression::do_traverse`, `do_flatten`, `do_check_types`, `do_copy`, `do_get_backend`, `do_dump_expression`, and `Expression::make_type_guard`.
- Heap allocation support: `Heap_expression::do_type`, `do_get_backend`, `do_dump_expression`, and `Expression::make_heap_expression`.
- Receive expression support: `Receive_expression::do_type`, `do_check_types`, `do_flatten`, `do_get_backend`, `do_export`, `do_dump_expression`, `do_import`, and `Expression::make_receive`.
- Runtime metadata expressions: local classes `Type_descriptor_expression`, `GC_symbol_expression`, `Ptrmask_symbol_expression`, and `Type_info_expression`, plus factories `Expression::make_type_descriptor`, `make_gc_symbol`, `make_ptrmask_symbol`, and `make_type_info`.
- Slice helpers: `Slice_info_expression::do_type`, `do_get_backend`, `do_dump_expression`, `Expression::make_slice_info`, `Slice_value_expression` traversal/type/backend/dump/copy methods, `Expression::make_slice_value`, and `Expression::find_makeslice_call`.
- Interface helpers: local classes `Interface_info_expression`, `Interface_value_expression`, and `Interface_mtable_expression`, plus factories `Expression::make_interface_info`, `make_interface_value`, and `make_interface_mtable_ref`.
- Miscellaneous lowered expression nodes: `Struct_field_offset_expression`, `Label_addr_expression`, `Conditional_expression`, `Compound_expression`, `Backend_expression`, and factories `make_struct_field_offset`, `make_label_addr`, `make_conditional`, `make_compound`, and `make_backend`.
- Import parsing: `Expression::import_expression`, `Expression::import_expression_without_suffix`, and `Expression::import_identifier`.
- Expression-list helpers: `Expression_list::traverse`, `copy`, and `contains_error`.
- Numeric constant implementation: destructor, copy/assignment, equality, clearing, setters/getters, conversion helpers, range/type checking, expression reconstruction, and hashing for `Numeric_constant`.

## Control Flow

Composite literal processing starts by resolving omitted nested literal types using `depth_` and `key_path_`. The resolver walks through array, slice, and map element/key/value types until it reaches the concrete literal type. Struct keyed literals are rewritten early by `resolve_struct_keys`: the incoming key/value list is converted into a field-indexed value list, duplicate and unknown fields are rejected, and `traverse_order_` records source traversal order for later semantics.

Array and slice literals use two paths. Unkeyed values lower directly to `make_array`; keyed values are parsed as alternating key/value entries, validate constant nonnegative integer keys, detect duplicates, and optionally sort out-of-order keys through `IVT_triple` while preserving traversal order. `resolve_array_length` handles `[...]` by deriving the length from either the value count or the maximum keyed index plus one.

Map literals must have keys. `do_determine_type` applies key and value type contexts; `do_check_types` verifies assignability. `lower_map` rejects missing keys and checks duplicate constant keys for strings, numerics, and booleans using hash buckets plus exact equality checks before producing `Map_construction_expression`.

Type assertions flatten the asserted expression into a temporary when repeated evaluation is unsafe. Type checking requires the left expression to be an interface; for assertions to a non-interface type, it checks whether the asserted type implements the source interface. Backend emission converts interface-to-interface separately from assignment-style conversion to a concrete type.

Heap expressions allocate storage for the operand type, create a backend temporary for the allocated pointer, and assign the operand into allocated memory. If the element has no pointers or stack allocation was selected, assignment is direct. Otherwise the code creates an extra temporary and emits either `GCWRITEBARRIER` for direct interface-like single pointer cases or `TYPEDMEMMOVE` with a type descriptor, then wraps it through `gogo->check_write_barrier`.

Receive expressions first validate channel direction and type. Flattening creates an address-taken temporary receiver for the channel element. Backend emission calls runtime `CHANRECV1(channel, &temp)` and returns a compound expression whose value is the temporary.

Metadata expression classes are mostly static-initializer nodes. They translate types into type descriptor pointers, GC symbol pointers, ptrmask symbols, size/alignment/ptrdata integer constants, slice fields, interface fields, method-table globals, field offsets, or label addresses. Most backend generation delegates layout or symbol creation to `Type`, `Gogo`, and `Backend`.

Interface method-table lowering builds or reuses an immutable backend struct keyed by interface type, concrete type, and pointer/value receiver mode. It may emit an external immutable reference when a public hidden-method table belongs to another package; otherwise it constructs a static table containing the concrete type descriptor followed by function code references for each interface method.

Expression import parsing first imports an atom, then repeatedly consumes call suffixes and index/slice suffixes. Atom import handles unary/binary constants and operators, receive, nil, conversion, temporary references, and identifiers. Identifier import resolves package-qualified names through local bindings, package bindings, and globals, and only accepts variables, result variables, functions, and function declarations.

`Numeric_constant` control flow is organized around the `classification_` discriminator. Constructors and assignment copy the active GMP/MPFR/MPC storage. Conversion and range-checking methods branch by classification and target type, normalize negative zero for floating/complex constants, reject truncation from float/complex to integer where needed, round to concrete float/complex precision, and set the constant invalid after issuing errors.

## State And Invariants

- `Composite_literal_expression` state includes `type_`, `depth_`, `has_keys_`, `vals_`, `all_are_names_`, `key_path_`, and `traverse_order_`. After successful struct-key resolution, `has_keys_` is false and `vals_` is field-indexed rather than source key/value pairs.
- Composite literal value lists encode keyed array/map literals as alternating key and value expressions. Several loops assume this pair structure and assert or increment iterators accordingly.
- Struct literals can contain `NULL` value slots after keyed rewriting; type determination and checks must tolerate missing fields.
- `traverse_order_` is used when source evaluation order differs from layout order, especially keyed structs and out-of-order keyed arrays.
- `Heap_expression` depends on `allocate_on_stack_` to bypass write barriers and on `etype->has_pointer()` / `etype->is_direct_iface_type()` to choose direct assignment, `GCWRITEBARRIER`, or `TYPEDMEMMOVE`.
- `Receive_expression` owns `temp_receiver_`, created during flattening and required later by backend generation.
- `Interface_info_expression::do_type` caches synthesized method-table pointer types in a static map keyed by `Interface_type*`.
- `Interface_mtable_expression` caches both its synthesized method table type and backend immutable variable in `method_table_type_` and `bvar_`.
- `Numeric_constant` manually owns GMP/MPFR/MPC union storage. `classification_` must always describe the initialized union member; `clear()` resets it to `NC_INVALID`.
- Numeric constants use abstract numeric types when `type_` is null, and concrete `set_type` checks may mutate both `type_` and rounded numeric value.

## Dependencies

- Frontend semantic classes: `Expression`, `Expression_list`, `Type`, `Type_context`, `Struct_type`, `Array_type`, `Map_type`, `Named_type`, `Interface_type`, `Function_type`, `Struct_field`, `Typed_identifier`, `Named_object`, `Package`, `Gogo`, and `Traverse`.
- Lowering and statement infrastructure: `Statement_inserter`, `Temporary_statement`, `Statement::make_temporary`, `Statement::make_assignment`, `Statement::make_statement`, `Translate_context`, and `Block`.
- Backend API: `Bexpression`, `Bstatement`, `Btype`, `Bvariable`, `Bfunction`, constructor expressions, struct field expressions, temporary variables, immutable structs, pointer/address/indirect expressions, conditional/compound expressions, and backend layout queries.
- Runtime calls: `Runtime::CHANRECV1`, `Runtime::GCWRITEBARRIER`, `Runtime::TYPEDMEMMOVE`, and `Runtime::MAKESLICE`.
- Type metadata generation: `Type::type_descriptor_pointer`, `gc_symbol_pointer`, `needs_gcprog`, `gc_ptrmask_var`, backend size/alignment/ptrdata queries, `descriptor_ptrdata`, and type descriptor pointer types.
- Import/export infrastructure: `Import_expression`, `Import_function_body`, `Export_function_body`, `Import::read_qualified_identifier`, export format version checks, package bindings, and function-body temporary references.
- Diagnostics and assertions: `go_error_at`, `report_error`, `go_assert`, `go_unreachable`, `saw_errors`, and localized message strings.
- Numeric libraries: GMP `mpz_*`, MPFR `mpfr_*`, MPC `mpc_*`, `mpc_precision`, and related rounding modes.
- Standard library containers and algorithms: `std::vector`, `std::pair`, `std::find`, `std::sort`, and `Unordered_map`.

## Risks And Edge Cases

- The chunk begins immediately after the definition of `Composite_literal_key_expression`; its class fields and behavior are outside this range.
- `Composite_literal_expression::do_traverse` avoids traversing struct field keys to prevent false self-initializer errors. This depends on correctly resolving whether a keyed literal is a struct before the type is fully stable.
- `resolve_struct_keys` replaces `vals_` with a new list without deleting the old list in the visible code. That may be intentional ownership transfer/leak tolerance in the frontend, but local lifetime ownership is not obvious from this chunk.
- The struct-key path has special handling for hidden names and imported package usage. Incorrect name packing or package-usage rollback can cause either false unknown-field errors or inaccurate unused-import accounting.
- Keyed array lowering relies on `unsigned long` for indexes and then separately checks target `int` width. Very large constants, negative constants, non-integer constants, and keyed `[...]` length inference all have distinct diagnostic paths.
- In `Composite_literal_expression::make_array`, array bound checking uses `this->vals_` rather than the `vals` parameter for the unkeyed length check. That is probably equivalent for ordinary lowering, but the function signature suggests a potential maintenance trap if called with transformed values.
- Map duplicate detection only handles constant string, numeric, and boolean keys in this lowering pass. Nonconstant duplicate keys remain runtime semantics.
- `Type_guard_expression::do_flatten` intentionally stores unsafe-to-repeat operands in temporaries; missing this pass before backend emission would duplicate side effects.
- `Heap_expression::do_get_backend` embeds write-barrier handling because backend conversion may create new heap expressions after the normal write-barrier pass. This is a phase-ordering-sensitive invariant.
- `Receive_expression::do_get_backend` assumes `temp_receiver_` was created by flattening. If backend generation is reached before flattening, the temporary reference construction would be invalid.
- Interface method-table construction assumes the concrete type is either a named type or a struct type and that every interface method lookup succeeds. Ambiguous or missing methods should have been rejected earlier.
- `Interface_info_expression::do_type` uses a static cache keyed by raw `Interface_type*`; this assumes interface type nodes are stable and canonical enough for cache reuse.
- Import parsing suffix handling uses textual export-format tokens. Malformed streams can desynchronize parser state, but error reporting is routed through `Import_function_body::saw_error`.
- `Numeric_constant::check_int_type` has intricate signed minimum-value logic using `mpz_scan1` and `mpz_scan0`; off-by-one mistakes here would affect representability at integer type boundaries.
- `Numeric_constant::hash` is explicitly approximate for floats and complex values, so callers must still perform exact equality after hash matches, as `lower_map` does.

## Unresolved Cross-Chunk References

- The declarations for all expression classes, enum values such as `EXPRESSION_*`, `Type_info`, `Slice_info`, `Interface_info`, and the members referenced here are in headers or earlier chunks.
- The start of `Composite_literal_key_expression` and the parser/lowering code that builds composite literal key/value lists are before line 18108.
- Construction-expression classes returned here, such as `Struct_construction_expression`, `Fixed_array_construction_expression`, `Slice_construction_expression`, and `Map_construction_expression`, are defined elsewhere in `expressions.cc` or neighboring chunks.
- Type assignability, interface implementation checks, hidden-name packing, package usage accounting, and backend type layout logic are owned by `Type`, `Interface_type`, `Gogo`, `Package`, and backend code outside this span.
- Runtime function definitions and ABI contracts for `CHANRECV1`, `GCWRITEBARRIER`, `TYPEDMEMMOVE`, and `MAKESLICE` are outside this chunk.
- The remaining `Numeric_constant` methods after `hash` continue beyond line 22035; this report covers only the visible part of numeric constant implementation.
- This is only a chunk report. It does not merge adjacent reports and does not mark any checklist item complete.
