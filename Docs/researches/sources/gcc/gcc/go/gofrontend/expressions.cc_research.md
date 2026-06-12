# Research: sources/gcc/gcc/go/gofrontend/expressions.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d5185041f27f_0001: lines 1-9497
- chunk_40b0a58076e5_0002: lines 9498-18107
- chunk_b8a3e6d0158f_0003: lines 18108-22035

## Synthesized Findings

### chunk_d5185041f27f_0001 lines 1-9497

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


### chunk_40b0a58076e5_0002 lines 9498-18107

# Chunk Research: chunk_40b0a58076e5_0002

Source path: `sources/gcc/gcc/go/gofrontend/expressions.cc`  
Line range: 9498-18107

## Scope

This chunk covers the middle of the Go frontend expression implementation. It starts inside `Builtin_call_expression::do_flatten` handling for builtins, then covers builtin `make`, `append`, constants, type checking, backend emission, export, and the bulk of ordinary `Call_expression`. It then covers call result projection, generic index lowering, array/string/map index implementations, field and interface method references, allocation, and struct/array/slice/map composite literal construction. The range ends inside `Composite_literal_key_expression`.

## APIs and Responsibilities

### Builtin calls

- `Builtin_call_expression::lower_make` lowers predeclared `make` for slices, maps, and channels. It validates integer len/cap arguments through `check_int_value`, chooses 32-bit or 64-bit runtime entry points, creates slice headers from `MAKESLICE` results, and uses `MAKEMAP_SMALL`, `MAKEMAP`, `MAKEMAP64`, `MAKECHAN`, or `MAKECHAN64` as appropriate.
- `Builtin_call_expression::flatten_append` implements `append` after type checking and evaluation-order handling. It creates temporaries for the original slice and lengths, grows the slice through `Runtime::GROWSLICE` when needed, optimizes `append(s, make([]T, len, cap)...)` by zeroing the new tail directly, performs `copy` or `memmove` for varargs slice/string append, assigns individual arguments for non-varargs append, and can write directly to an assignment LHS to avoid an unnecessary write barrier.
- `check_int_value`, `real_imag_type`, `complex_type`, `one_arg`, and `array_len_is_constant` are helper APIs for builtin validation and constant folding.
- `do_is_constant`, `do_is_untyped`, and `do_numeric_constant_value` implement constant and untyped behavior for `len`, `cap`, unsafe size/alignment/offset builtins, and `real`, `imag`, `complex`.
- `do_discarding_value`, `do_type`, `do_determine_type`, and `do_check_types` encode builtin result types and static validation for `new`, `make`, `delete`, `len`, `cap`, `print`, `println`, `close`, `panic`, `recover`, unsafe `Sizeof`/`Alignof`/`Offsetof`, `copy`, `append`, `real`, `imag`, `complex`, `unsafe.Add`, and `unsafe.Slice`.
- `do_get_backend` emits backend expressions for non-lowered builtins: direct length/capacity loads, print runtime calls, panic/recover/close runtime calls, numeric unsafe constants, and backend real/imag/complex expressions. `copy`, `append`, `make`, `new`, `unsafe.Add`, and `unsafe.Slice` are expected to be lowered before backend emission.
- `do_export` serializes builtin calls into export data, including unsafe package-qualified names for `unsafe.Add` and `unsafe.Slice`.

### Ordinary calls and intrinsics

- `Call_expression::lower_builtin` rewrites direct references to predeclared builtins into `Builtin_call_expression`.
- `do_lower` allocates result temporaries for multi-result calls and rewrites immediate bound-method calls into direct function calls with an explicit receiver when not deferred or concurrent.
- `do_flatten` inserts temporaries around arguments requiring assignment conversion, tries `intrinsify`, and preserves the requested result type for generated equality helpers.
- `intrinsify` recognizes direct calls in `sync/atomic`, `runtime/internal/sys`, `runtime`, `math/bits`, `runtime/internal/atomic`, `internal/abi`, and `bootstrap/internal/abi`. It maps those to GCC/runtime builtins for byte swapping, bit counting, leading/trailing zero counts, caller PC/SP, atomic loads/stores/exchanges/CAS/adds/and/or, and function-PC extraction.
- `do_add_conversions`, `get_function_type`, `result_count`, `results`, `set_expected_result_count`, recover-call hooks, error gating, and `do_type` provide call metadata and state access.
- `do_determine_type` lowers builtin/type-conversion calls, simplifies `f(g())` when `g` returns multiple results, determines result type including multi-result pseudo-type, applies parameter contexts, and rewrites varargs.
- `rewrite_varargs` builds an explicit slice literal for trailing variadic arguments or passes through an existing slice when `...` is used.
- `do_check_types` validates receiver assignability, result-count expectations, variadic use, argument counts, and parameter assignability.
- `do_get_backend` builds backend calls for direct functions, closures, indirect function values, and interface methods. It appends closure state as the backend closure argument and stores multi-result calls into `call_temp_` before returning references to that temporary.
- Export, dump, copy, and inlining-cost helpers round out the call API.

### Multi-result projections

- `Call_result_expression` represents one result of a multi-result call after `simplify_multiple_results`. It traverses the underlying call once, derives its type by result index, and emits backend field access from the call's result temporary.

### Indexing and slicing

- `Index_expression` is the generic parsed form. It determines contexts from the left operand, checks whether the operation is array/slice/string/map indexing or slicing, reports invalid cases, handles addressability and nil checks, and lowers to `Array_index_expression`, `String_index_expression`, or `Map_index_expression`.
- `Array_index_expression` handles array and slice index/slice operations. It validates index integer-ness and constant bounds, marks array operands address-taken for array slicing, flattens unsafe subexpressions to temporaries, emits runtime bounds checks in gc-compatible order, computes addressability, and builds backend element loads or slice header constructors.
- `String_index_expression` mirrors array/slice logic for strings. It validates indexes including constant string lengths, flattens string/start/end, emits bounds checks, returns `byte` for indexing or string for slicing, and constructs backend byte loads or string headers.
- `Map_index_expression` validates map keys, flattens keys to addressable temporaries, avoids copies for string-from-byte-slice conversion used as a transient map key, calls `get_value_pointer`, and emits dereferences of the returned value pointer. `get_value_pointer` chooses optimized runtime accessors for fast32, fast64, and string maps, or fat-value access for large zero values.

### Field and interface references

- `Field_reference_expression` mostly passes through field references, but its lowering path detects struct fields tagged `go:"track"` and emits a `Runtime::FIELDTRACK` call plus a unique global byte-array descriptor.
- `Interface_field_reference_expression` handles interface method references and method values. It can extract the method function pointer from an interface method table, extract the underlying object, flatten the receiver expression for method values, type/check the referenced method, and create or look up method-value thunks.
- `create_thunk` synthesizes a closure-compatible function that pulls the receiver interface value out of a closure and calls the target interface method with forwarded parameters.
- `do_get_backend` for interface method values builds a heap-allocated closure struct containing thunk code and receiver value, converts it to the method type, and emits an explicit nil check that panics through `Runtime::PANIC_MEM`.

### Allocation and composite literals

- `Allocation_expression` represents `new(T)`/heap allocation or stack allocation. It checks `go:notinheap`, copies allocation flags, creates stack temporaries when `allocate_on_stack_` is set, or calls `gogo->allocate_memory` otherwise.
- `Ordered_value_list` supports deterministic or explicit-order traversal for composite literal values.
- `Struct_construction_expression` handles struct literal constant/static/zero checks, contextual type determination, assignability checks including imported unexported fields, interface conversions, backend struct constructors, export, and dump.
- `Array_construction_expression` handles array/slice literal value common logic: constant/static/zero checks, element type determination and checking, interface conversions, backend constructors with optional explicit indexes, export, and dump.
- `Fixed_array_construction_expression` is the fixed-array backend specialization.
- `Slice_construction_expression` builds a hidden fixed-array value for slice literal storage, optionally stack-allocates storage during flattening when escape analysis marks it non-escaping, and emits a slice header pointing at stack, static, or heap storage.
- `Map_construction_expression` converts key/value pairs into an array of `{__key, __val}` structs during flattening, stores it in an address-taken temporary, and emits `Runtime::CONSTRUCT_MAP` with descriptor, count, entry size, value offset, and entries pointer.
- `Composite_literal_key_expression` is a parser-time unresolved key/name. In this range it resolves non-struct-literal keys by local/global lookup, reports undefined names, exposes resolved type, and lowers to the resolved expression.

## Control Flow

Builtin lowering proceeds in stages. Early lowering rewrites direct builtins, later type determination sets builtin argument/result context, and flattening performs side-effect ordering and runtime-call rewrites. Several builtins are deliberately handled in different phases: `append` is flattened after type checking and order evaluation, `copy` and unsafe slice/add are lowered before backend emission, while constant unsafe builtins are computed directly in `do_numeric_constant_value` and only materialized as integer constants in `do_get_backend`.

Ordinary calls follow a parallel pipeline. `do_determine_type` lowers builtin calls or type conversions, simplifies multi-result argument forwarding, sets `type_`, determines parameter contexts, and rewrites variadic arguments. `do_lower` allocates a result struct temporary for multi-result calls and special-cases direct bound-method calls. `do_flatten` finalizes conversion temporaries and replaces eligible calls with intrinsic expressions. `do_get_backend` then distinguishes direct named calls, closure calls, indirect function values, and interface methods before constructing backend call arguments and optional closure operands.

Indexing starts generic. `Index_expression::do_determine_type` and `do_check_types` classify by left operand type and validate index/slice shape. `do_lower` replaces the node with the specialized array/string/map form. Specialized flattening inserts temporaries and runtime checks; backend generation assumes these nodes are flattened and subexpressions are safe.

Composite literals generally determine and validate element/field types first, add explicit interface conversions later, and then choose backend construction strategy. Struct and fixed-array literals can directly build backend constructors. Slice literals synthesize hidden array storage. Map literals synthesize an addressable constructor array and then call runtime construction.

## State and Invariants

- `Builtin_call_expression::seen_` prevents recursive constant evaluation loops for `len`, `cap`, `Sizeof`, `Alignof`, and `Offsetof`.
- `Builtin_call_expression` preserves deferred/concurrent flags and lowered varargs state when copied.
- `Call_expression` carries `lowered_`, `type_`, `types_are_determined_`, `expected_result_count_`, `call_temp_`, `call_`, `is_varargs_`, `varargs_are_lowered_`, deferred/concurrent flags, equality-function marker, and issued-error marker.
- Multi-result calls rely on `call_temp_` being created during lowering and then used by both `Call_expression::do_get_backend` and `Call_result_expression::do_get_backend`.
- `Array_index_expression` and `String_index_expression` use `is_flattened_` and `needs_bounds_check_` to avoid repeated lowering/check insertion.
- `Map_index_expression` caches `value_pointer_`; flattening guarantees it is multi-evaluation-safe before backend dereference.
- `Field_reference_expression::called_fieldtrack_` suppresses duplicate fieldtrack lowering for a single expression node.
- Interface method thunks are cached in static `Interface_field_reference_expression::interface_method_thunks` keyed by `Interface_type*` and method name.
- `Allocation_expression` tracks `allocate_on_stack_` and `no_zero_`, affecting backend allocation strategy.
- Composite literal nodes retain type objects, value lists, optional explicit indexes/traverse order, and in slice/map cases hidden storage or constructor temporaries.

## Dependencies

- Core frontend classes: `Expression`, `Call_expression`, `Builtin_call_expression`, `Type`, `Array_type`, `Map_type`, `Interface_type`, `Struct_type`, `Function_type`, `Named_object`, `Variable`, `Block`, and `Statement`.
- Runtime call enum values: `MAKESLICE`, `MAKESLICE64`, `MAKEMAP_SMALL`, `MAKEMAP`, `MAKEMAP64`, `MAKECHAN`, `MAKECHAN64`, `GROWSLICE`, `CHECK_MAKE_SLICE`, `BUILTIN_MEMMOVE`, `BUILTIN_MEMSET`, `MEMCLRHASPTR`, map access/delete functions, print functions, panic/recover/close functions, atomic builtins, bit-operation builtins, `CONSTRUCT_MAP`, `FIELDTRACK`, and `PANIC_MEM`.
- Backend API: `Bexpression`, `Bstatement`, `Bfunction`, `Btype`, backend constructor, call, assignment, compound, conditional, pointer offset, indirect, array index, struct field, temporary variable, conversion, zero-expression, and expression-statement builders.
- Numeric libraries and helpers: `Numeric_constant`, GMP `mpz_t`, MPFR `mpfr_t`, MPC `mpc_t`, `set_mpz_from_int64`, and `mpc_precision`.
- Frontend services: `Gogo` lookup, package path/name helpers, lowering/flattening callbacks, thunk/function creation, hidden-name unpacking, escape/heap allocation helpers, write-barrier helpers, and backend type-size/alignment queries.
- Export and diagnostics infrastructure: `Export_function_body`, `Ast_dump_context`, `go_error_at`, `go_assert`, `go_unreachable`, `saw_errors`, and translated diagnostic strings.

## Risks and Edge Cases

- Evaluation order is fragile. `append`, `copy`, map indexes, indexing bounds checks, and intrinsic CAS all introduce temporaries to avoid duplicate evaluation or incorrect side effects.
- Write-barrier correctness is explicitly handled in `flatten_append`: direct assignment to an existing slice can omit a barrier only when the pointer value does not change; element assignments may need explicit write barriers because append flattening runs after the normal write-barrier pass.
- Integer-size decisions differ by target. `make`, `unsafe.Slice`, atomics, and `math/bits` intrinsics branch on `int`, `uintptr`, or pointer size and may deliberately fall back on 32-bit targets for 64-bit atomic alignment concerns.
- Constant bounds checking uses GMP values and must clear allocated `mpz_t` values on every path; this chunk contains several paths where cleanup is conditional on validity flags.
- Map fast-path key handling casts the address of a key temporary to `uint32*` or `uint64*`; correctness depends on flattening having made the key addressable and on map algorithm selection matching runtime expectations.
- Interface method value backend generation assumes thunks were already created during a descriptor pass; missing thunks become backend errors.
- Field tracking creates unique globals and unique sections during expression lowering. Repeated references can still create multiple fieldtrack calls across distinct expression nodes; the comment identifies this as a known limitation.
- Slice and string zero-length slicing avoid pointer advancement to prevent keeping adjacent objects live. This is a GC liveness-sensitive invariant.
- Composite literals involving interface fields/elements are conservatively not treated as constant/static/zero initializers because implicit interface conversions can materialize non-zero interface values.
- `Map_construction_expression::do_export` and other export methods assume value lists are non-null in contexts where they are used; callers must not export malformed literal nodes.

## Unresolved Cross-Chunk References

- The chunk begins in the middle of `Builtin_call_expression::do_flatten`; preceding cases for builtin lowering, including the start of `copy` handling and any setup before line 9498, are outside this chunk.
- Definitions of the expression classes, member fields, and enum values such as `BUILTIN_*`, `SLICE_INFO_*`, `STRING_INFO_*`, and `TYPE_INFO_*` are outside this range.
- Runtime enum declarations and runtime implementations for all `Runtime::Function` values are external to this file chunk.
- `Expression::check_bounds`, `Expression::make_slice_value`, `Expression::make_type_descriptor`, `Expression::make_type_info`, `Expression::convert_for_assignment`, `Expression::make_heap_expression`, and many other expression factories are referenced but defined elsewhere in this file or other chunks.
- Bound-method lowering in `Call_expression::do_lower` starts in this chunk, but any surrounding call-lowering setup before and after the displayed method body should be reconciled with adjacent chunks.
- `Array_construction_expression::get_constructor` is partially truncated in this chunk report's source read but lies inside the requested lines; it should be reconciled in the merged per-file report against exact source to preserve details of indexed array constructor emission.
- The chunk ends inside `Composite_literal_key_expression`; any factory function or subsequent composite literal parser/lowering integration after line 18107 belongs to the next chunk.


### chunk_b8a3e6d0158f_0003 lines 18108-22035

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

