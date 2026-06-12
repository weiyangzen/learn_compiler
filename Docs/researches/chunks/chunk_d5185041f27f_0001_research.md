# Chunk Research: chunk_d5185041f27f_0001

Source path: `sources/gcc/gcc/go/gofrontend/expressions.cc`  
Line range: 1-9497

## Scope

This chunk covers the first 9,497 lines of the Go frontend expression implementation. It starts with the base `Expression` dispatch layer and covers concrete expression classes for errors, type expressions, variable/temporary/sink references, function references and descriptors, unknown-name resolution, literal constants, named constants, `nil`/`iota`, type conversions, unsafe conversions, unary and binary expressions, string concatenation, bound method values, parser selectors, and the beginning of builtin-call lowering/flattening. The chunk ends mid-`Builtin_call_expression::do_flatten`, inside the `BUILTIN_COPY` case.

## APIs And Entry Points

The main public/factory APIs exposed in this chunk are static `Expression::make_*` constructors and expression-wide helpers:

- Base traversal/type/backend/error helpers: `Expression::traverse`, `traverse_subexpressions`, `set_location`, `determine_type`, `determine_type_no_context`, `get_backend`, `dump_expression`, `report_error`, `unused_value_error`, `set_is_error`.
- Assignment and conversion helpers: `convert_for_assignment`, `convert_type_to_interface`, `convert_interface_to_interface`, `convert_interface_to_type`, `unpack_direct_iface`, `pack_direct_iface`, `get_interface_type_descriptor`.
- Backend utility helpers: `backend_numeric_constant_expression`, `check_bounds`, `comparison`.
- Constructors for this range: `make_error`, `make_type`, `make_var_reference`, `make_enclosing_var_reference`, `make_temporary_reference`, `make_set_and_use_temporary`, `make_sink`, `make_func_reference`, `make_func_descriptor`, `make_func_descriptor_type`, `make_func_code_reference`, `make_unknown_reference`, `make_boolean`, `make_string`, `make_string_typed`, `make_string_info`, `make_string_value`, `make_integer_z`, `make_integer_ul`, `make_integer_sl`, `make_integer_int64`, `make_character`, `make_float`, `make_complex`, `make_const_reference`, `make_nil`, `make_iota`, `make_cast`, `make_unsafe_cast`, `make_unary`, `make_dereference`, `deref`, `make_binary`, `make_string_concat`, `make_bound_method`, `make_selector`.
- Import/export entry points implemented here for constants and operators include boolean/string/integer/unary/binary/type-conversion import/export logic and `export_name`, `export_constant_type`, `finish_export_constant_type`.

Most APIs are virtual hooks implemented by subclasses: `do_traverse`, `do_lower`, `do_flatten`, `do_type`, `do_determine_type`, `do_check_types`, `do_get_backend`, `do_copy`, constant-value probes, addressability/nil-check hooks, export/import, inlining cost, and AST dump output.

## Control Flow

Expression processing follows the frontend pass pipeline. Parser-level or unresolved nodes are first typed by `do_determine_type`, then lowered by `do_lower`, flattened by `do_flatten` when ordering/temporaries/runtime calls are needed, checked by `do_check_types`, and finally translated by `do_get_backend`.

The base `Expression::traverse` first gives `Traverse` visitors a chance to replace or skip an expression, then calls the concrete `do_traverse`. `Set_location` is a specialized traversal that avoids shared or singleton-like expressions whose `do_copy` returns `this`.

Name resolution is centralized in `Unknown_expression::do_determine_type`. It replaces unknown names with `Type_expression`, `Func_expression`, `Const_expression`, or `Var_expression`, reports unresolved names/types/packages, marks variables used, and propagates iota values into constants. `Unknown_expression::do_lower` then returns the resolved expression.

Constant flow is intentionally early. Literal classes keep abstract types until context requires concrete types. `Type_conversion_expression::do_lower`, `Unary_expression::do_lower`, and `Binary_expression::do_lower` fold numeric/string constants before backend lowering to preserve Go's unlimited precision constant semantics. Constant loops are guarded by `Const_expression::seen_` and an explicit `Find_named_object` traversal.

Conversion flow splits by source/target type:

- Assignment conversion handles identical/alias types, interface-to-interface, interface-to-concrete, concrete-to-interface, nil-to-slice, numeric casts, pointer/struct/array unsafe casts, and no-op fallback.
- Concrete-to-interface builds the interface first word as either a type descriptor or an itab and stores either a direct interface value, address of a constant, or heap/stack allocation.
- Interface-to-interface uses `get_interface_type_descriptor` and runtime `ASSERTITAB` or `REQUIREITAB` as needed, then preserves the object pointer.
- Interface-to-concrete emits a descriptor equality check or `runtime.eqtype`, calls `PANICDOTTYPE` on failure, then unpacks or dereferences the object slot.
- String/integer/slice conversions lower to constants where possible or runtime calls such as `INTSTRING`, `SLICEBYTETOSTRING`, `SLICERUNETOSTRING`, `STRINGTOSLICEBYTE`, and `STRINGTOSLICERUNE`. Escape analysis flags decide whether temporary conversion buffers are stack allocated.
- Slice-to-pointer-to-array conversions are lowered with a length check and `PANIC_SLICE_CONVERT`.

Unary flow handles `*&x` simplification, address-taken propagation after escape analysis, constant folding for `+`, `-`, and `^`, temporary creation for nil-checked dereferences, static-initializer addressability, and backend nil checks via conditional `PANIC_MEM`. Address expressions may synthesize implicit variables for constants, string/static composite literals, GC roots, and slice initializers.

Binary flow handles constant numeric/string folding, struct/array/interface comparison lowering, string concatenation grouping, operator type inference, and runtime safety checks. Struct comparisons are lowered field-by-field or to `memcmp`; array comparisons use `memcmp` for identity-comparable arrays or generated equality functions; interface comparisons call runtime equality helpers. Backend integer division and shift generation inserts conditional panics or well-defined overflow behavior to match Go semantics.

Selector flow is parser-level. `Selector_expression::do_determine_type` resolves either a field/method on a value via `Type::bind_field_or_method` or a method expression from a type. Method expressions synthesize wrapper functions that make the receiver the first parameter and call the resolved method or interface method.

Bound method value flow is delayed until flattening unless called directly elsewhere. `Bound_method_expression::create_thunk` synthesizes thunk functions and closure types, cached in `method_value_thunks`. `do_flatten` builds a closure containing function code and receiver value, possibly stack-allocates it by escape result, emits nil checks for embedded/pointer receivers, and casts the closure pointer to the function type.

Builtin flow starts by mapping known builtin names to enum codes in the constructor. In this chunk, `do_lower` handles constant builtins, `new`, `make`, `recover`, `delete` key casting, and print argument temporaries. `do_flatten` begins with `append` dispatch and enters `copy`, but its full behavior is outside this chunk.

## State And Data

Important local state visible in this chunk:

- `Expression::classification_` is the coarse node kind and is changed to `EXPRESSION_ERROR` for error suppression.
- `Expression::location_` is propagated selectively by `Set_location`.
- Literal nodes store optional context-derived `Type*` fields so abstract constants can later become concrete.
- `Const_expression` stores `type_`, `seen_`, `is_iota_`, and `iota_value_` to avoid recursive constant evaluation and handle const-declaration iota.
- `Unknown_expression` stores the original/resolved `Named_object*`, an optional lowered expression, iota state, and an error-suppression flag.
- `Temporary_reference_expression` increments temporary use counts and may mark temporaries address-taken.
- `Sink_expression` lazily allocates a backend temporary of the contextual type.
- `Func_descriptor_expression::descriptor_type` is static shared state for function descriptor layout; each descriptor expression caches `dvar_`.
- `Bound_method_expression::method_value_thunks` caches method-value thunk functions by original method object.
- `Type_conversion_expression` uses flags such as `no_escape_`, `no_copy_`, and `may_convert_function_types_` to guide backend/runtime lowering.
- `Unary_expression` tracks escape/address behavior, forced temporaries, nil-check classification, GC-root/slice-initializer flags, and cached result type.
- `Binary_expression` stores operator, left/right expressions, and inferred type.
- `Builtin_call_expression` stores `gogo_`, builtin code, recursion guard `seen_`, and recover-argument state.

The code allocates most AST nodes with `new` and sometimes deletes folded string operands, relying on frontend ownership conventions rather than local RAII. Multi-precision constants use GMP/MPFR/MPC objects and must be explicitly initialized and cleared.

## Dependencies

This chunk depends heavily on:

- Frontend semantic classes from `gogo.h`, `types.h`, `statements.h`, `expressions.h`, `runtime.h`, `backend.h`, `export.h`, `import.h`, `lex.h`, `ast-dump.h`, and diagnostics helpers.
- `Type` APIs for identity/assignability/convertibility/comparability, backend type generation, interface method table generation, array/struct metadata, named/function/receiver handling, and abstract constant typing.
- `Gogo` APIs for lowering, function generation, thunks, initializer/GC-root names, runtime/package checks, nil-check thresholds, escape/debug settings, and backend access.
- `Runtime::make_call` and runtime function IDs including itab/type assertions, interface equality, memcmp/string compare, integer/string and slice/string conversions, allocation-related builtins, recover, and panic helpers.
- Backend interfaces for variables, expressions, immutable/implicit structs, temporaries, assignments, compound expressions, conditionals, constructors, function code references, address/indirect/convert/binary/unary expressions, and constants.
- `Named_object`, `Variable`, `Function`, `Function_type`, `Named_constant`, `Method`, `Struct_type`, `Array_type`, `Interface_type`, `Map_type`, and `Temporary_statement`.
- GMP/MPFR/MPC for exact numeric constants.

## Risks And Edge Cases

- Several helpers assert pass ordering invariants: many backend paths assume type checking/lowering already made expressions safe, e.g. interface conversions require multi-eval-safe RHS, string comparisons require safe operands, and method-value thunk lookup assumes the function-descriptor pass has already created thunks.
- `Set_location` must keep its excluded classification list in sync with expressions whose copy/location behavior is shared; missing a shared expression could mutate locations globally.
- Direct-interface packing/unpacking recursively handles one-field structs and one-element arrays. Changes to direct-interface layout or backend aggregate rules would affect `unpack_direct_iface`/`pack_direct_iface`.
- Interface conversion and comparison behavior depends on runtime helper semantics and on `gogo->need_eqtype()` for shared-library descriptor identity. Incorrect descriptor/itab logic can produce wrong panics or equality results.
- Constant folding has explicit overflow guards but still contains "hope for the best" fallback comments for unresolved abstract constants reaching backend generation.
- GMP mutation risk exists in unary `^` handling: `eval_constant` obtains an `mpz_t uval` and modifies it for signed fixed-width adjustment before clearing. This appears local, but future refactors must preserve GMP ownership/copy semantics.
- `Binary_expression::do_lower` constructs `Type_context subcontext(this->type_, this->type_->is_abstract())` after folding, assuming `type_` is non-null. That depends on type determination running before lowering for such expressions.
- Backend lowering for shifts and integer division reuses already-built left/right backend expressions in multiple conditional expressions. `do_flatten` compensates by temporizing unsafe operands for shifts/division/string ops; removing that would duplicate side effects.
- Bound method values are sensitive to escape analysis. Runtime package compilation rejects unexpected heap escape, and nil-check construction for embedded fields depends on `Method::Field_indexes` shape.
- Method expression wrapper generation starts/finishes functions inside expression typing. It must preserve current Gogo function/block state and handle erroneous methods cleanly.
- Builtin handling is only partially visible in this chunk. The `BUILTIN_COPY` flatten path is cut off after checking for error arguments, so risks and final behavior for copy flattening, append lowering, and later builtin type/backend handling require later chunks.

## Unresolved Cross-Chunk References

- `Builtin_call_expression::do_flatten` continues after line 9497; `BUILTIN_COPY` behavior is incomplete in this chunk, and later cases likely cover `close`, `delete`, `panic`, `print/println`, `recover`, `real/imag/complex`, `len/cap`, unsafe builtins, and backend lowering.
- `Builtin_call_expression::lower_make`, `flatten_append`, constant evaluation, type checking, copying, backend generation, and export handling start after this chunk.
- Direct-call optimization for bound methods is referenced as handled by `Call_expression::do_lower`, which is outside this chunk.
- Array/string/map index expressions, field/interface field references, allocation, composite literals, heap/receive/type-info/slice/interface helper expressions, import dispatch, expression-list implementation, and `Numeric_constant` implementation are outside this chunk even though this chunk calls their factories and methods.
- Runtime helper definitions and backend implementation details are external to this file; this chunk only constructs calls/backend nodes.
- Type-level logic for comparability, assignability, interface implementation, method lookup, generated equality functions, and descriptor/itab construction is in `types.*` and related files.
