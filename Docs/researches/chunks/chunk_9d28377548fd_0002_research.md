# Chunk Research: chunk_9d28377548fd_0002

Source: `sources/gcc/gcc/gimple-fold.cc`
Line range: 8329-11632

## Scope

This chunk covers the middle-to-late section of `gimple-fold.cc`. It starts inside `fold_truth_andor_for_ifcombine`, after the initial argument setup and logical-code normalization, and continues through comparison folding helpers, GIMPLE statement-to-constant folding, constant aggregate/reference folding, C++ virtual method lookup helpers, indirect-reference simplification, rewriting potentially undefined operations so they can be executed unconditionally, GIMPLE expression/call builder APIs, vector and size-building helpers, and statement property predicates for non-negativity and integer-valued reals.

The requested range begins in the middle of a large function. Earlier local declarations, helper definitions such as `decode_field_reference`, `compute_split_boundary_from_align`, `make_bit_field_load`, `build_split_load`, and `reuse_split_load`, and the first validation of `fold_truth_andor_for_ifcombine` are outside this chunk but are required to understand the opening control flow.

## APIs And Entry Points

Externally visible functions in this chunk include:

- `fold_truth_andor_for_ifcombine(...)`: returns a folded tree for logical AND/OR of two comparisons, optionally split through `separatep`.
- `maybe_fold_and_comparisons(...)` and `maybe_fold_or_comparisons(...)`: public comparison-combining entry points that try direct/asymmetric folding and match.pd-based folding.
- `gimple_fold_stmt_to_constant_1(...)` and `gimple_fold_stmt_to_constant(...)`: fold GIMPLE statements to constants or simplified values using valueization callbacks.
- `fold_ctor_reference(...)`, `fold_const_aggregate_ref_1(...)`, and `fold_const_aggregate_ref(...)`: fold references into constant constructors and aggregates.
- `gimple_get_virt_method_for_vtable(...)` and `gimple_get_virt_method_for_binfo(...)`: devirtualization helpers for vtable/BINFO method lookup.
- `gimple_fold_indirect_ref(...)`: simplifies dereferences through addresses, pointer-plus expressions, arrays, vectors, and complex values.
- `arith_code_with_undefined_signed_overflow(...)`, `gimple_needing_rewrite_undefined(...)`, and the two public `rewrite_to_defined_unconditional(...)` overloads.
- The `gimple_build(...)` overload family for tree codes, combined functions, and `code_helper`, plus `gimple_convert`, `gimple_convert_to_ptrofftype`, `gimple_build_vector_from_val`, `gimple_build_vector`, and `gimple_build_round_up`.
- `gimple_stmt_nonnegative_warnv_p(...)` and `gimple_stmt_integer_valued_real_p(...)`.

Important static helpers defined in this range include `or_var_with_comparison`, `or_var_with_comparison_1`, `or_comparisons_1`, `get_base_constructor`, `fold_array_ctor_reference`, `fold_nonarray_ctor_reference`, the internal `rewrite_to_defined_unconditional`, `gimple_build_valueize`, `gimple_build_insert_seq`, and assignment/call/PHI property helpers.

## Bit-Field Compare Combination

Lines 8329-9142 complete `fold_truth_andor_for_ifcombine`. The function tries to merge two field comparisons into one wider compare, or two aligned compares when fields straddle access boundaries.

The opening logic rewrites some non-equality comparisons into equality or inequality bit tests:

- Signed `< 0` and `>= 0` comparisons become sign-bit `NE_EXPR`/`EQ_EXPR` tests while saving the original precision in `lsignbit` or `rsignbit`.
- Unsigned `< power_of_two`, `>= power_of_two`, `<= power_of_two_minus_one`, and `> power_of_two_minus_one` comparisons become masked equality/inequality tests against zero.
- Any comparison not reduced to `EQ_EXPR` or `NE_EXPR` is rejected.

The function then decodes all four comparison operands through `decode_field_reference`. It tracks field base objects, bit sizes, bit positions, signedness, reverse storage order, masks, sign-bit extension state, XOR-derived compare state, original loads, and per-operation source locations. It rejects volatile references, mismatched left-side base objects, mismatched reverse-order flags, and cases where one side is a load but the other is not. If the right comparison's operands are swapped versions of the left comparison's base object, it swaps the recorded right-side state and comparison code.

State is highly packed into local variables:

- `ll_*` and `rl_*` describe the two fields from the first combined operand.
- `lr_*` and `rr_*` describe constants or fields from the second combined operand.
- `l_const`/`r_const` are set only when both right-hand comparison operands are integer constants.
- `parts`, `first1`, and `maybe_separate` control one-part vs split two-part combined compares and whether the caller may replace the two original conditions separately.
- `ld_arg`, `bitpos`, `bitsiz`, `shifted`, `toshift`, and `xmask` describe the loaded or constant operand fragments used by each combined compare.

For sign-test cases, the function further narrows masks to the relevant sign bit, with special handling for zero-extended values and XOR-derived tests. It also allows the "wrong" comparison polarity only for a one-bit masked compare against zero, rewriting that into a compare against the bit set.

Mode selection is conservative. The left combined operand first tries `get_best_mode` for a single access containing both fields. If that fails, it computes an alignment boundary with `compute_split_boundary_from_align`, tries two word-sized modes, and as a last resort tries double-word access modes when the enclosing type alignment permits it. Split state records whether the first or second combined compare should be emitted first and whether a split condition can be returned through `separatep`.

For constant right-hand sides, constants are checked for valid sign or zero extension before being shifted into the combined type. Constants that place bits outside their field mask trigger `OPT_Wtautological_compare` and fold to a known boolean. Overlapping masks with disagreeing constants also fold to a known boolean, avoiding later generation of impossible combined compares.

For non-constant right-hand sides, the function requires corresponding field widths, signedness, reverse storage order, and relative bit positions. It separately selects access modes for the right-side object, requiring compatible split points when both sides split. Loads are then created or reused with `make_bit_field_load`, `build_split_load`, and `reuse_split_load`.

Final compare construction iterates over `parts`. Each part unshares operands, applies split masks, compensates for pre-shifted loads, right-shifts one operand to line up bit positions, converts the wider operand to the smaller compare type when needed, applies `BIT_AND_EXPR` masks, and builds an `EQ_EXPR` or `NE_EXPR`. If there are two parts, the result is either a combined logical expression using the original logical code or split between the function return and `*separatep`.

Key risks:

- The function depends on exact VUSE equality for load compatibility. It deliberately rejects mixed load/non-load cases to avoid SRA and memory-ordering mistakes.
- Endianness and reverse-storage-order adjustments are subtle and duplicated for left/right operands.
- Split-load correctness depends on the boundary chosen by earlier helpers outside this chunk.
- There is an unresolved local TODO about reusing an existing load when `ll` and `rl` share the same load, referencing PR 118206.

## Boolean Comparison Folding

`maybe_fold_and_comparisons` first tries `and_comparisons_1` in both operand orders, then falls back to `maybe_fold_comparisons_from_match_pd` with `BIT_AND_EXPR`.

The OR side is implemented in this chunk:

- `or_var_with_comparison` handles SSA boolean definitions. If the input is inverted, it applies De Morgan's law by calling `and_var_with_comparison_1` with an inverted comparison and then canonicalizes the result.
- `or_var_with_comparison_1` recognizes identities like `var || (var != 0)`, `var || (var == 0)`, and reassociates/redistributes boolean `BIT_IOR_EXPR` and `BIT_AND_EXPR` definitions against a second comparison. It uses recursive calls to `maybe_fold_or_comparisons` for inner SSA comparison definitions and collapses constants and duplicate boolean results.
- `or_comparisons_1` combines direct comparisons with identical or swapped operands through `combine_comparisons`. It also looks through `(SSA_NAME == 0/1)` or `(SSA_NAME != 0/1)` when the SSA definition is an assignment or a PHI. PHI folding succeeds only when all non-self arguments fold to the same boolean result and uses dominator checks to avoid loop/self-reference hazards.
- `maybe_fold_or_comparisons` calls `or_comparisons_1` in both orders, then tries `maybe_fold_comparisons_from_match_pd` with `BIT_IOR_EXPR`.

These routines depend on comparison helpers defined earlier in the file, match.pd simplification hooks, SSA def-use APIs, dominator availability, and boolean-result equivalence predicates.

## Statement-To-Constant Folding

`gimple_fold_stmt_to_constant_1` first tries `gimple_simplify` with `gimple_match_op`. If the simplified result is a GIMPLE value, or can be handled by `mprts_hook`, it returns that result and optionally dumps the simplification.

For `GIMPLE_ASSIGN`, it handles:

- Single RHS SSA names by returning the valueized value.
- Non-invariant `ADDR_EXPR` by resolving a base and offset with `get_addr_base_and_unit_offset_1` and building an invariant address when possible.
- Full vector constructors by valueizing each element and building a vector if all elements are constant.
- `OBJ_TYPE_REF` by folding the wrapper away when the valueized callee is invariant.
- Reference RHS nodes by valueizing key operands and delegating to `fold_const_aggregate_ref_1`.
- Declarations by returning `get_symbol_constant_value`.
- `POINTER_PLUS_EXPR` of `&x + CST` by returning an invariant `ADDR_EXPR` over a `MEM_REF`.
- Boolean `EQ_EXPR`/`NE_EXPR` forms by canonicalizing `bool != 0` and `bool == 1` to the boolean operand after valueization.
- GIMPLE ternary RHS by valueizing all three operands and calling `fold_ternary_loc`.

For `GIMPLE_CALL`, it handles selected internal functions:

- UBSan checked add/sub/mul are folded as their arithmetic operation when operands fold safely to a non-overflowing integer constant.
- `IFN_BUILTIN_EXPECT` returns its first argument if it valueizes to an integer constant.
- Multiplication by zero and subtraction of equal operands are recognized as overflow-free special cases.

Normal builtin calls are folded when the valueized function is an address of a compatible builtin declaration; arguments are valueized into a stack array and passed to `fold_builtin_call_array`.

`gimple_fold_stmt_to_constant` wraps this by requiring the result to be `is_gimple_min_invariant`.

## Constructor And Aggregate Reference Folding

`get_base_constructor` resolves the constructor or constant backing a base expression and updates a bit offset. It understands `MEM_REF`, valueized SSA names, `VAR_DECL`, `CONST_DECL`, `VIEW_CONVERT_EXPR`, nested `ARRAY_REF`/`COMPONENT_REF`, direct `CONSTRUCTOR`, and generic constant classes. Its `error_mark_node` convention is inverted relative to `ctor_for_folding`: here it means an implicit zero initializer that can fold to zero.

`fold_array_ctor_reference` folds array or vector constructor accesses. It computes low bound, element size, target array index, and inner bit offset. For accesses spanning multiple elements, it native-encodes adjacent constructor elements into a fixed buffer, including `RAW_DATA_CST` support and zero-fill for unmentioned tail elements, then native-interprets the requested type. For single-element accesses, it handles byte `RAW_DATA_CST`, optionally treats `size == 0` as a request for the entire element, and recurses into `fold_ctor_reference`.

`fold_nonarray_ctor_reference` folds record/union constructor accesses. It walks constructor elements, computes field bit offsets and end offsets, handles flexible array member sizes from initializer values, rejects variable or imprecise sizes, rejects accesses spanning fields, and adjusts integral bit-field offsets for big-endian targets where storage is left-justified. It recurses into `fold_ctor_reference` for the selected field and returns zero for unmentioned fields when a type is known.

`fold_ctor_reference` is the central recursive API. It directly canonicalizes exact type/offset matches, requires constant poly size/offset for deeper work, supports full-size view conversion of scalar constants, native-encodes byte-aligned constant reads, dispatches to array/vector vs non-array constructor folding, and has an outermost fallback through `native_encode_initializer`. It rejects reverse-storage-order aggregate constructors.

`fold_const_aggregate_ref_1` folds references into constant aggregates. It rejects volatile references, folds declarations through symbol constants, handles constant strings, special-cases valueized variable array indexes, and otherwise uses `get_ref_base_and_extent` plus `get_base_constructor`. It rejects unknown constructors, imprecise max sizes, negative offsets, and reverse storage order. If direct constructor folding fails for an integral bit-field component, it tries the representative bit-field, folds that, and shifts/masks to the requested field. It also folds `REALPART_EXPR`/`IMAGPART_EXPR` of constant complex aggregate values.

Risks and constraints:

- Most folding requires constant sizes, offsets, and byte-oriented native encoding with `BITS_PER_UNIT == 8`.
- Nested variable-index references are explicitly called out as unsupported beyond iterative CCP.
- Reverse storage order is rejected in aggregate folding, while bit-field folding has target-endianness-specific handling.
- Multi-element constructor folding is bounded by `MAX_BITSIZE_MODE_ANY_MODE`.

## Virtual Method Lookup And Indirect References

`gimple_get_virt_method_for_vtable` maps a vtable variable, byte offset, and virtual-method token to a `FUNCTION_DECL`. It verifies that the input is a virtual `VAR_DECL`, obtains a foldable constructor, computes the element index, assumes C++ frontend vtables are simple unindexed arrays, strips nops from the selected entry, and returns `builtin_decl_unreachable` for ill-typed or out-of-range entries that imply undefined behavior. If the resolved function cannot be referenced in the current unit, `can_refer` is set false when provided; otherwise the helper returns null. Successful results force a cgraph node with `cgraph_node::get_create`.

`gimple_get_virt_method_for_binfo` obtains the vtable pointer from `BINFO_VTABLE`, normalizes it through `vtable_pointer_value_to_vtable`, then delegates to the vtable lookup helper.

`gimple_fold_indirect_ref` simplifies pointer dereferences:

- `*&p` becomes `p` when the pointed-to type conversion is useless.
- Dereferencing an array address becomes the first array element.
- Dereferencing a complex value address becomes the real part.
- Dereferencing a vector address becomes a zero-offset `BIT_FIELD_REF`.
- `*(p + CST)` can become a vector element `BIT_FIELD_REF`, the imaginary part of a complex object, or a `MEM_REF`.
- Dereferencing a pointer-to-array can recursively simplify the array and then select the lower-bound element.

The helper refuses alias-all pointer types and relies on langhook-compatible useless type conversions rather than exact type equality.

## Rewriting Undefined Operations

`arith_code_with_undefined_signed_overflow` classifies arithmetic codes whose signed overflow is undefined and can be expressed with unsigned arithmetic: absolute value, add, subtract, multiply, negate, and pointer plus.

`gimple_needing_rewrite_undefined` detects assignments that must be rewritten before being moved to unconditional execution. It returns true for:

- Boolean loads whose type precision is narrower than the mode and whose RHS is not already a bit-field-like load.
- Integral `VIEW_CONVERT_EXPR` from a wider integral value to a smaller integral LHS, which should become a cast.
- Signed-overflow-undefined arithmetic on integral or pointer LHS types with one of the classified arithmetic codes.

The internal `rewrite_to_defined_unconditional` performs the rewrite either in place at a GSI or into a returned sequence:

- Boolean loads are changed to load a mode-sized unsigned integer and then cast to the original boolean SSA name.
- Narrowing integral `VIEW_CONVERT_EXPR` assignments are rewritten as `NOP_EXPR`.
- Signed arithmetic operands are converted to the corresponding unsigned type, the operation is performed in that unsigned type, pointer plus is rewritten to plus, and a final conversion back to the original LHS is appended.
- `ABS_EXPR` is rewritten to `ABSU_EXPR`.

This code mutates the original statement and may create new SSA names and conversion statements, so callers must ensure SSA/update expectations match the chosen in-place vs sequence mode.

## GIMPLE Build APIs

`gimple_build_valueize` is a local valueization hook used by the builder API. It only valueizes SSA names whose defining statements are not associated with a basic block, matching fold-build behavior for statements in the currently built sequence.

`gimple_build_insert_seq` inserts a sequence before or after a GSI and chooses the with-update or without-update insertion primitive depending on whether `gsi->bb` is present.

The `gimple_build` overloads for tree codes build unary, binary, and ternary expressions. They first call `gimple_simplify`; if simplification fails, they allocate an SSA name, build an assignment, set the location, add it to a sequence, insert the sequence, and return the result. Special cases wrap `REALPART_EXPR`, `IMAGPART_EXPR`, `VIEW_CONVERT_EXPR`, and `BIT_FIELD_REF` in tree expression nodes before building the assignment.

The combined-function overloads build zero- to three-argument internal or builtin calls. Argument-bearing overloads simplify first; the zero-argument overload directly emits a call. Non-void calls get a fresh SSA result. Builtin calls resolve declarations with `builtin_decl_implicit`.

The `code_helper` overloads dispatch to either tree-code or combined-function versions. `gimple_convert` skips useless conversions and otherwise builds a `NOP_EXPR`. `gimple_convert_to_ptrofftype` converts to `sizetype` unless the operand is already pointer-offset compatible.

Vector and size helpers:

- `gimple_build_vector_from_val` builds a vector splat, using `VEC_DUPLICATE_EXPR` for variable-length vectors with nonconstant operands, returning a GIMPLE value directly when possible, and otherwise creating an SSA name or temporary register assignment.
- `gimple_build_vector` materializes a vector constructor when any encoded element is nonconstant; otherwise it returns the builder's constant vector.
- `gimple_build_round_up` emits `(old_size + align - 1) & -align` through the builder API and asserts an integral result type.

## Statement Property Predicates

`gimple_stmt_nonnegative_warnv_p` determines whether a statement computes a nonnegative value. It first asks the global range query for a floating range sign bit when supported. Otherwise, it dispatches by GIMPLE code:

- Assignments delegate to tree unary/binary/single nonnegative predicates based on RHS class.
- Calls delegate to `tree_call_nonnegative_warnv_p` using the combined function and first two arguments, requiring an LHS.
- PHIs require every argument to be nonnegative through `tree_single_nonnegative_warnv_p`.

`gimple_stmt_integer_valued_real_p` determines whether a floating-point result is known to have an integer value. Assignment, call, and PHI helpers delegate to corresponding tree-level integer-valued-real predicates. Ternary assignments are not handled and return false. PHIs require all arguments to satisfy the property.

Both predicate families carry a recursion `depth`; the nonnegative family also propagates `strict_overflow_p` when a result depends on undefined signed overflow assumptions.

## Dependencies

This chunk is tightly coupled to GCC tree/GIMPLE infrastructure:

- Tree representation and folding: `tree`, `TREE_CODE`, `TREE_TYPE`, `fold_build*`, `fold_unary`, `fold_binary_loc`, `fold_ternary_loc`, `fold_convert`, `build*`, `constant_boolean_node`, constructor APIs, and `canonicalize_constructor_val`.
- GIMPLE and SSA: `gimple`, `gcall`, `gimple_stmt_iterator`, `gimple_seq`, SSA name creation, statement mutation/update, `SSA_NAME_DEF_STMT`, PHI APIs, VUSE APIs, and GSI insertion APIs.
- Match/simplification: `gimple_simplify`, `gimple_match_op`, `gimple_simplified_result_is_gimple_val`, match.pd comparison folding, and optional `mprts_hook`.
- Wide integer and poly-int support: `wide_int`, `wi::*`, `offset_int`, `poly_int64`, `poly_uint64`, and related constant conversion helpers.
- Type, target, and storage-order data: `TYPE_PRECISION`, `TYPE_ALIGN`, `TYPE_SIZE`, scalar modes, vector subparts, endianness macros, reverse storage order, mode sizes, and `get_best_mode`.
- Diagnostics and dumps: `warning_at`, `OPT_Wtautological_compare`, `dump_file`, `dump_flags`, `TDF_DETAILS`.
- Devirtualization/cgraph: `BINFO_VTABLE`, `vtable_pointer_value_to_vtable`, `can_refer_decl_in_current_unit_p`, `builtin_decl_unreachable`, and `cgraph_node::get_create`.
- Range and value property APIs: `get_global_range_query`, `frange`, and tree-level nonnegative/integer-valued-real predicates.

## Unresolved Cross-Chunk References

- The opening function started before line 8329; initial parameter validation, local declarations, and the documented contract for `fold_truth_andor_for_ifcombine` are partially outside this chunk.
- `decode_field_reference`, `compute_split_boundary_from_align`, `make_bit_field_load`, `build_split_load`, and `reuse_split_load` are defined immediately before this range and are essential to the bit-field merge logic.
- `and_comparisons_1`, `and_var_with_comparison_1`, `combine_comparisons`, `canonicalize_bool`, `same_bool_result_p`, `same_bool_comparison_p`, and `maybe_fold_comparisons_from_match_pd` are outside this chunk.
- `canonicalize_constructor_val`, `ctor_for_folding`, `fold_read_from_constant_string`, `get_array_ctor_element_at_index`, and `can_native_interpret_type_p` are external to this range.
- `mprts_hook` is used as an optional simplification bridge but is not defined here.
- The public declarations for these functions and their callers live in headers or other compiler passes, not in this chunk.

## Risks

- Bit-field merging is correctness-sensitive around volatile rejection, VUSE equality, endianness, reverse storage order, sign extension, split-load boundaries, and source-location propagation.
- Constant aggregate folding can silently decline many cases; broadening it without respecting imprecise size/offset and reverse-storage-order checks risks incorrect constant propagation.
- Constructor folding relies on native byte encoding and bounded stack buffers, so changes to element-size or multi-element access logic must preserve `MAX_BITSIZE_MODE_ANY_MODE` limits.
- Vtable lookup assumes simple unindexed C++ frontend vtable constructors and intentionally maps malformed entries to unreachable behavior; non-C++ or LTO-streamed vtables are handled conservatively through `can_refer`.
- Rewriting undefined operations mutates statements and creates new SSA names. It is only safe when callers account for statement placement and SSA/update requirements.
- The builder API simplifies using different valueization behavior depending on whether the iterator is associated with a basic block; callers expecting full SSA following for detached sequences may get intentionally limited simplification.
