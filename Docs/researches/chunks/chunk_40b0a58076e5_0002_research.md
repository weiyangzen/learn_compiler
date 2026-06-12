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
