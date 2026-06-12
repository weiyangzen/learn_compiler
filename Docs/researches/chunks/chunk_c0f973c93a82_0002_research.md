# Chunk Research: chunk_c0f973c93a82_0002

Source: `sources/gcc/gcc/fold-const.cc`
Line range: 8558-16911

## Scope

This chunk covers a large middle slice of GCC's generic constant folder. It starts inside the tail of `native_interpret_int` and continues through native constant decoding, view-conversion folding, address-building helpers, unary/binary/ternary folding entry points, vector permutation folding, nonzero/nonnegative/finite/NaN predicates, constant relational folding, indirect-reference folding, pointer-offset utilities, byte-string extraction, nonzero-bit analysis, and the first part of `address_compare`.

The range is not function-aligned at either boundary. The opening lines finish integer native interpretation that began before line 8558. The ending lines stop after `address_compare` has decided that two bases are distinct and has begun computing object sizes; the final object-end comparison logic is in the next chunk.

## APIs And Entry Points

Externally visible or broadly shared APIs defined in this range include:

- `native_interpret_real`, `native_interpret_expr`, `can_native_interpret_type_p`, and `native_interpret_aggregate`: decode target-ordered byte buffers into GCC `tree` constants or constructors.
- `shift_bytes_in_array_left` and `shift_bytes_in_array_right`: bit-shift encoded byte arrays for non-byte-aligned extraction/encoding support.
- `build_fold_addr_expr_with_type_loc` and `build_fold_addr_expr_loc`: construct address expressions while simplifying `*&`, zero-offset `MEM_REF`, integer-base `MEM_REF`, and view conversions.
- `fold_unary_loc`, `fold_unary_ignore_overflow_loc`, `fold_binary_loc`, `fold_ternary_loc`, and `fold`: core public folding entry points for one-, two-, and three-operand tree expressions.
- `fold_vec_perm`, `fold_bit_and_mask`, `exact_inverse`, `multiple_of_p`, `expr_not_equal_to`, and `address_compare`: helper APIs used by match patterns and other middle-end code.
- Predicate families: `tree_expr_nonzero_p`, `tree_expr_nonzero_warnv_p`, `tree_expr_nonnegative_p`, `tree_expr_nonnegative_warnv_p`, finite/infinite/NaN/signaling-NaN/minus-zero predicates, and integer-valued-real predicates.
- Builder wrappers: `fold_build1_loc`, `fold_build2_loc`, `fold_build3_loc`, `fold_build_call_array_loc`, plus initializer variants that temporarily suppress trapping/signaling behavior.
- Constant access helpers: `get_array_ctor_element_at_index`, `fold_read_from_constant_string`, `fold_read_from_vector`, `fold_binary_to_constant`, `fold_unary_to_constant`, `fold_abs_const`, `fold_build_cleanup_point_expr`, `fold_indirect_ref_1`, `build_fold_indirect_ref_loc`, `fold_indirect_ref_loc`, `fold_ignored_result`, `round_up_loc`, `round_down_loc`, `ptr_difference_const`, `convert_to_ptrofftype_loc`, `fold_build_pointer_plus_loc`, `fold_build_pointer_plus_hwi_loc`, `getbyterep`, `c_getstr`, and `tree_nonzero_bits`.

Static helpers in this chunk include `native_interpret_fixed`, `native_interpret_complex`, `native_interpret_vector_part`, `native_interpret_vector`, `fold_view_convert_vector_encoding`, `fold_view_convert_expr`, `fold_truth_andor`, comparison canonicalizers, `pointer_may_wrap_p`, `maybe_nonzero_address`, `fold_comparison`, vector permutation helpers, `fold_addr_of_array_ref_difference`, `mask_with_tz`, label-detection helpers for conditional folding, constant negation/not/relational helpers, `split_address_to_core_and_offset`, and the private recursive form of `tree_nonzero_bits`.

## Native Constant Interpretation

The native-interpretation block translates target byte representations into `tree` constants:

- Integer decoding, whose function begins before this chunk, calculates the target byte count from the type or scalar integer mode, validates `len`, builds a `wide_int` from the buffer, and returns `wide_int_to_tree`.
- `native_interpret_fixed` checks mode byte size and `HOST_BITS_PER_DOUBLE_INT`, reads a `double_int`, converts it with `fixed_from_double_int`, and returns `build_fixed`.
- `native_interpret_real` reads up to 24 bytes into six 32-bit target words, explicitly accounts for `WORDS_BIG_ENDIAN`, `BYTES_BIG_ENDIAN`, `UNITS_PER_WORD`, and subword floating modes, calls `real_from_target`, and returns `build_real`.
- `native_interpret_complex` decodes adjacent real and imaginary payloads using `native_interpret_expr` on the element type.
- `native_interpret_vector_part` handles boolean vectors with sub-byte elements by reading single bits, and otherwise repeatedly decodes element-sized chunks through `native_interpret_expr`.
- `native_interpret_vector` requires constant vector byte size and delegates to `native_interpret_vector_part`.
- `native_interpret_expr` dispatches by `TREE_CODE`. For `REAL_TYPE`, it does a round-trip encode comparison after clearing type padding, rejecting values whose bit representation is not preserved.
- `native_interpret_aggregate` decodes arrays and records into `CONSTRUCTOR`s. It recursively handles nested arrays/records, skips padding and empty fields, uses bit-field representatives when possible, creates temporary representation types with `find_bitfield_repr_type` when needed, and rejects PDP-endian bit-field cases where byte and word endianness differ.

State here is mostly local buffers and constructor vectors, but correctness depends on global target macros and type metadata such as `TYPE_SIZE_UNIT`, `TYPE_PRECISION`, scalar modes, field offsets, and endian configuration. Most failures are conservative `NULL_TREE` punts.

## View Conversion And Addresses

`shift_bytes_in_array_left` and `shift_bytes_in_array_right` mutate byte buffers to shift carried bits across adjacent array elements. The left-shift routine treats `ptr[0]` as the low byte; the right-shift routine supports big-endian extraction.

`fold_view_convert_vector_encoding` implements a VLA-friendly constant vector view conversion by:

- Reading enough encoded bytes from an input `VECTOR_CST`.
- Preserving stepped vector patterns only when the destination element is an integer of the same size.
- Computing a least-common-multiple sequence size between source pattern bits and destination element bits.
- Reinterpreting the buffer with `native_interpret_vector_part`.

`fold_view_convert_expr` is the scalar/general view-conversion path. It refuses non-8-bit host/target bytes, prefers the vector-encoding path for vector constants, stack-allocates larger buffers when the destination size fits `WIDE_INT_MAX_PRECISION`, calls `native_encode_expr`, and decodes the result via `native_interpret_expr`.

`build_fold_addr_expr_with_type_loc` simplifies address construction. It removes `WITH_SIZE_EXPR`, folds `&*p` and `&MEM_REF[p,0]` back to `p` with type conversion, folds `&MEM_REF[integer,off]` into `POINTER_PLUS_EXPR`, converts `&VIEW_CONVERT_EXPR(x)` into a converted address of `x`, and otherwise builds `ADDR_EXPR`. `build_fold_addr_expr_loc` supplies the natural pointer type.

## Unary Folding

`fold_unary_loc` is the main unary folder. Its top-level control flow is:

- Assert the tree code has one operand and strip sign-preserving or mode-preserving conversions depending on operator class.
- Fold constant operands through `const_unop`.
- Run generated `generic_simplify`.
- Push unary operations through `COMPOUND_EXPR` and `COND_EXPR`, with special care to avoid conversion-pushing recursion.
- Dispatch by opcode for local transformations.

Important transformations include:

- `NON_LVALUE_EXPR`: drops non-lvalue wrappers when legal.
- Conversions and float/fix conversions: canonicalize converted comparisons, convert addresses of zero-offset base components in C++-style upcasts, move constant RHS assignments outside conversions, push casts into integer `BIT_AND_EXPR`, simplify pointer-plus casts when sanitizer constraints allow, distribute casts over bit-not and narrow integer multiply.
- `VIEW_CONVERT_EXPR`: turns view-converted `MEM_REF` into a typed `MEM_REF` while preserving reverse-storage-order state.
- `NEGATE_EXPR`, `ABS_EXPR`, `BIT_NOT_EXPR`, `TRUTH_NOT_EXPR`, and `INDIRECT_REF`: delegate to specialized helpers or simple identities such as `*&X -> X` for mutable decls.

`fold_unary_ignore_overflow_loc` wraps `fold_unary_loc` and resets overflow on integer conversion constants to match the original operand, avoiding later VRP confusion.

## Truth, Comparison, And Pointer Folding

`fold_truth_andor` handles optimized truth conjunction/disjunction forms. It factors common operands from expressions like `(A || B) && (A || C)`, builds range tests, merges opposite arms, combines component references, and optionally transforms short-circuit operations into non-short-circuit forms when `LOGICAL_OP_NON_SHORT_CIRCUIT`/`param_logical_op_non_short_circuit` allow it and sanitizer coverage is not active.

`maybe_canonicalize_comparison_1` and `maybe_canonicalize_comparison` reduce the magnitude of constants in signed-overflow-undefined comparisons by switching strict/non-strict relational operators and warning through `fold_overflow_warning` when the transformation relies on undefined signed overflow.

`pointer_may_wrap_p` decides whether `base + offset + bitpos` might wrap. It requires pointer type, nonnegative bit positions, constant or absent offsets without overflow, no addition overflow, known pointed-to size, and a total offset within object bounds. It has a special array `ADDR_EXPR` size check.

`maybe_nonzero_address` queries `symtab_node` state when available, creates entries during initializer folding when a constant answer is needed, treats C++ constexpr non-symtab decls and automatic function-local objects as nonzero, and otherwise returns unknown.

`fold_comparison` is the common equality and ordering comparison folder. It:

- Decomposes pointer expressions into base objects, byte offsets, and bit positions for `ADDR_EXPR` and `POINTER_PLUS_EXPR`.
- Folds same-base pointer comparisons to constants or offset comparisons when equality, undefined pointer overflow, decl/string bases, or equal offsets make it safe.
- Simplifies equal-offset comparisons to base-address comparisons.
- Folds ordinary non-weak symbol address vs null comparisons while preserving the `&ptr->firstmember == 0` quality-of-implementation exception.
- Combines constants around signed integral comparisons when overflow is undefined.
- Uses `twoval_comparison_p` and `eval_subst` to reduce expressions built from two related comparison values to one of the six relational comparisons or a constant.

## Binary Folding

`fold_binary_loc` is the largest function in this chunk and the central two-operand folder. Its setup strips conversions, folds constant pairs with `const_binop`, canonicalizes commutative and comparison operand order, runs `generic_simplify`, then pushes operations through compound/conditional/comparison operands before entering a large switch.

Major switch families:

- `MEM_REF`: collapses nested `MEM_REF` addresses and component addresses into a base plus accumulated offset.
- `POINTER_PLUS_EXPR`: converts integer-plus-integer pointer forms into a typed integer addition followed by pointer conversion.
- `PLUS_EXPR`, `MINUS_EXPR`, and `POINTER_DIFF_EXPR`: fold modulo idioms, factor multiply/add patterns, simplify array-reference address differences, transform easy negations, fold complex add/sub with zero real or imaginary parts when NaNs/signed zeros permit, and use a shared reassociation block.
- The `bit_rotate` label recognizes shift/or/add/xor rotate idioms with constant counts, `Z - B`, or `-B & (Z - 1)` forms, only for unsigned complete modes.
- The `associate` label splits expressions into variable, negative variable, constants, and literals using cross-chunk helpers, recombines them with `associate_trees`, avoids overflow-sensitive reassociation, rejects no-op reassociation to prevent infinite recursion, and preserves subtraction when needed for unsigned multiplicative folding.
- `MULT_EXPR`: rewrites `x * -C`, extracts multiply/divide factors through `extract_muldiv`, folds `z * conj(z)` for integer complex and for floating complex only under unsafe math, and rotates complex values by `+-I` when NaNs/signed zeros permit.
- Bitwise operators: canonicalize `(X & C1) | C2`, fold `(X & 1) ^ 1`, simplify `!X & 1`, drop known-zero mask bits from multiply/mask patterns, and remove unsigned-char masks after extension.
- Division and modulus: avoid unsafe floating divide-by-zero folding, distribute negations when legal, convert exact multiples to `EXACT_DIV_EXPR`, simplify positive `A / (B << N)` to a shift, and use `extract_muldiv`.
- Shifts and rotates: reject negative constant shifts and distribute constant rotates over constant bit operations.
- Truth operators: drop neutral constants while preserving sequence points, fold contradictions/tautologies like `!X && X`, `X || !X`, XOR identities, range-bound refinements, and delegate to `fold_truth_andor`.
- Equality and inequality: call `fold_comparison`, simplify boolean comparisons, rewrite bit-test comparisons, call `optimize_bit_field_compare`, turn `strlen(p) == 0` into `*p == 0`, simplify single-bit inverted masks, cancel XOR terms, and reduce some complex equality cases to scalar comparisons.
- Ordering comparisons: call `fold_comparison`, fold real `X +- C` vs `X` under NaN rules, simplify absolute-value comparisons against zero, and convert unsigned `X < (1 << Y)` or `>=` to shift-and-zero tests.
- Unordered/ordered floating comparisons: strips widening float extensions when the reduced precision still matches the truth type.
- `COMPOUND_EXPR`: drops a side-effect-free left operand unless doing so would create a null pointer constant.

The function is highly state-dependent: it consults `optimize`, `flag_associative_math`, sanitizer flags, `in_gimple_form`, overflow behavior encoded in types, target mode precision, NaN/signed-zero/trapping math flags, and warning state. Most transformations return newly folded trees using `fold_build*`; otherwise they return `NULL_TREE` so callers can keep the original expression.

## Vector And Ternary Folding

`fold_mult_zconjz` computes `z * conj(z)` as a complex value whose real part is `real(z)^2 + imag(z)^2` and whose imaginary part is zero, using `save_expr` for nontrivial input.

Vector permutation support includes:

- `vec_cst_ctor_to_array`: copies `VECTOR_CST` or `CONSTRUCTOR` elements into a fixed array, zero-filling missing constructor elements and rejecting nested vector constructor elements.
- `valid_mask_for_fold_vec_perm_cst_p`: validates VLA-compatible selectors. It requires power-of-two pattern counts, selector length multiple of pattern count, constant nonnegative power-of-two steps, no crossing between input vectors, step multiples compatible with input patterns, and natural stepped sequences for selected input elements.
- `fold_vec_perm_cst`: chooses a VLA-friendly result encoding when possible, falls back to constant-length result encoding, resolves selector elements to one of the two input vectors with `can_div_trunc_p`, and builds a `tree_vector_builder`.
- `fold_vec_perm`: asserts vector length compatibility, folds two `VECTOR_CST`s through `fold_vec_perm_cst`, or falls back to fixed-length constructor/vector arrays.

`fold_bit_and_mask` is a match-pattern helper for simplifying `((A bitop N) +/- B) & M` when `M` is a low-bit mask and `N` either covers or avoids those low bits. It returns the type in which a simplified operation should be performed and writes replacement operands into `pmop`.

`contains_label_p` and its walker prevent constant-condition `COND_EXPR` folding from discarding operands that contain labels reachable from outside the subtree. `fold_ternary_loc` handles:

- Constructor `COMPONENT_REF` lookup.
- Constant `COND_EXPR`/`VEC_COND_EXPR` selection, vector condition lowering to `VEC_PERM_EXPR`, comparison-driven min/max-like conditional folding, branch swapping by condition inversion, boolean conditional identities, sign-bit conditional masks, and truth conditional rewrites.
- `BIT_FIELD_REF` folding from vector constants or by native encode/decode for byte-aligned constant bit-field extracts.
- `VEC_PERM_EXPR` folding through selector builders and `fold_vec_perm`.
- `BIT_INSERT_EXPR` folding into integer bit masks or vector element replacement.

## Fold Wrappers And Mutation Checking

`fold` dispatches constants, variable-length calls via `fold_call_expr`, ordinary expression classes to `fold_unary_loc`, `fold_binary_loc`, or `fold_ternary_loc`, and special cases such as array constructor indexing, vector constructor conversion to `VECTOR_CST`, and `CONST_DECL` initial values.

Under `ENABLE_FOLD_CHECKING`, a wrapper version of `fold` calculates an MD5 checksum of the input tree before and after folding. `fold_checksum_tree` recursively hashes tree nodes while deliberately ignoring mutable caches and permitted side effects such as declaration assembler names, symtab nodes, type pointer/reference caches, alias sets, placeholder flags, and warning-suppression bits. `fold_check_failed`, `print_fold_checksum`, and `debug_fold_checksum` support diagnostics.

`fold_build1_loc`, `fold_build2_loc`, and `fold_build3_loc` are builder wrappers: they call the corresponding folder and build the raw expression if no fold was possible. In fold-checking builds, they checksum operands before and after to catch accidental mutation. `fold_build_call_array_loc` similarly tries `fold_builtin_call_array` before building a call. The initializer wrappers use `START_FOLD_INIT`/`END_FOLD_INIT` to temporarily disable signaling NaNs, trapping math, rounding math, trapv, and to set `folding_initializer`.

## Multiplicity And Numeric Predicates

`multiple_of_p` proves whether `top` is a multiple of `bottom` for integer expressions. It handles identical operands, bitwise-and power-of-two masks, multiplication, shifts, plus/minus, conversions, `SAVE_EXPR`, conditionals, SSA definitions, and polynomial integer constants. It respects wrapping: non-power-of-two reasoning stops when arithmetic may wrap unless the caller supplies `nowrap`, which is stripped at conversions.

Floating classification predicates include:

- `tree_expr_finite_p`: true only when an expression cannot contain NaN or infinity.
- `tree_expr_infinite_p` and `tree_expr_maybe_infinite_p`.
- `tree_expr_signaling_nan_p`, `tree_expr_maybe_signaling_nan_p`, `tree_expr_nan_p`, and `tree_expr_maybe_nan_p`.
- `tree_expr_maybe_real_minus_zero_p`.

These predicates recurse through selected arithmetic, conversions, conditionals, `SAVE_EXPR`, and selected combined builtins such as fabs/fmin/fmax. They use `HONOR_NANS`, `HONOR_SNANS`, `HONOR_INFINITIES`, and `HONOR_SIGNED_ZEROS` to short-circuit when the target math mode makes the condition irrelevant.

Nonnegative predicates are split into unary, binary, single-node, call, invalid-RHS, and dispatcher functions. They prove unsigned types nonnegative, handle truth values except signed one-bit booleans, reason about abs with undefined signed overflow, zero-extension, multiply precision, min/max with NaNs, selected builtins, SSA definitions up to `param_max_ssa_name_query_depth`, and C++ `TARGET_EXPR` initializers. The public `tree_expr_nonnegative_p` emits a strict-overflow warning if the proof depended on undefined signed overflow.

Nonzero predicates mirror this shape for unary, binary, and single-node expressions. They prove address expressions nonzero via `maybe_nonzero_address`, constants and SSA ranges through `expr_not_equal_to`, nonzero multiplicative expressions under undefined overflow, plus expressions with nonnegative operands, `MAX_EXPR` positive cases, and bitwise-or. `expr_not_equal_to` queries value ranges with `get_range_query(cfun)` and combines that with known nonzero bits from `get_nonzero_bits`.

Integer-valued-real predicates prove whether a floating expression has an integral value. They accept integer-to-float conversions, abs/conversions of integral-valued values, arithmetic/min/max of integral-valued operands, rounding builtins, fmin/fmax of integral-valued operands, constants checked by `real_isinteger`, conditionals, and SSA definitions through `gimple_stmt_integer_valued_real_p`.

## Constant Access And Reference Folding

`get_array_ctor_element_at_index` walks array/vector constructors, respecting explicit indices, `RANGE_EXPR` ranges, implicit next-index positions, low bounds, signedness quirks for unsigned domains with wrapped max/min, `RAW_DATA_CST` spans, and gimple sortedness assumptions. It returns the matching value and optionally the constructor vector index.

`fold_binary_to_constant` and `fold_unary_to_constant` call the normal folders and return only folded constants. `fold_read_from_constant_string` extracts a byte from a constant string through an indirect reference or array reference when the index and element mode are one-byte constants. `fold_read_from_vector` extracts a vector constant or constructor element when the poly index is known and in range.

`fold_negate_const`, `fold_abs_const`, `fold_not_const`, and `fold_relational_const` implement low-level constant creation. `fold_relational_const` handles real NaNs under trapping-math rules, fixed-point constants, complex equality/inequality, vector comparisons with scalar or vector boolean results, and integer equality/order comparisons after normalizing relational operators.

`fold_build_cleanup_point_expr` wraps side-effecting expressions in `CLEANUP_POINT_EXPR` except where return expressions' payloads do not require it.

`fold_indirect_ref_1` simplifies indirections through addresses and pointer-plus expressions:

- `*&CONST_DECL` becomes the declaration initializer.
- `*&x` becomes `x`, with a string-read special case.
- `*(T *)&array` becomes `array[low_bound]`.
- `*(T *)&complex` becomes `REALPART_EXPR`; offset one element becomes `IMAGPART_EXPR`.
- `*(T *)&vector` or offset vector elements become `BIT_FIELD_REF`.
- `*(T *)array_pointer` becomes `(*array_pointer)[low_bound]` when sizes are suitable for current gimple state.

`build_fold_indirect_ref_loc` and `fold_indirect_ref_loc` are construction/preservation wrappers. `fold_ignored_result` strips non-side-effecting unary, binary, comparison, compound, and conditional wrappers from an expression whose value is unused.

## Pointer, Byte, And Bit Utilities

`round_up_loc` and `round_down_loc` build rounded integer expressions. They first use `multiple_of_p` for nonconstant values, then choose power-of-two bit masking or divide/multiply sequences. Constant round-up preserves and updates overflow state.

`split_address_to_core_and_offset` decomposes `ADDR_EXPR`, SSA-defined `ADDR_EXPR`, `POINTER_PLUS_EXPR`, and other pointer expressions into a core address, bit position, and optional tree offset. It strips `MEM_REF` offsets when they can be represented as constant bit positions.

`ptr_difference_const` uses that decomposition to prove two addresses have the same core and constant byte difference. It requires byte-aligned bit positions, equal cores by `operand_equal_p`, and either two foldable constant offsets or no dynamic offsets.

`convert_to_ptrofftype_loc`, `fold_build_pointer_plus_loc`, and `fold_build_pointer_plus_hwi_loc` normalize offsets to `sizetype` and build folded `POINTER_PLUS_EXPR`s.

`getbyterep` and `c_getstr` extract a pointer to a constant byte/string representation from a tree. They depend on `byte_representation` or `string_constant`, constant offset and memory size, one-byte element type for C string mode, and correct NUL termination when `strsize` is not requested. `getbyterep` reports the remaining byte count including the terminating NUL and treats offsets beyond explicit initialization but inside the array as an empty string.

`tree_nonzero_bits` computes an over-approximation of bits that may be nonzero. It handles constants, SSA known bits, wrappers, bitwise operations, conditionals, conversions, addition when operands have disjoint known bits, and constant shifts. Unknown cases return all ones for the requested precision.

## Address Comparison

The visible part of `address_compare` supports match-pattern address comparison simplifications. It accepts comparison code, operand type, two `ADDR_EXPR` operands or SSA names defined by `ADDR_EXPR`, output references for bases and offsets, and a `generic` flag.

Control flow in the visible portion:

- Strip SSA names to defining `ADDR_EXPR`s, assert address operands, and compute bases plus unit offsets with `get_addr_base_and_unit_offset`.
- Fold `MEM_REF` bases by adding `mem_ref_offset` and replacing the base with the underlying pointer operand.
- Punt if either base is unavailable.
- In generic folding, punt on variables with value expressions because those expressions can refer to fields or elements of other variables.
- If both bases are in the symbol table, query `symtab_node::equal_address_to`; otherwise compare decls, SSA names, and string constants by identity.
- Treat distinct `STRING_CST`s with identical bytes as equal, assuming string merging.
- If bases are known equal, return `1` when equality/inequality, equal offsets, undefined pointer overflow, or decl/string pointer comparisons make offset comparison safe; otherwise return unknown.
- If bases are known different and the operation is equality/inequality, reject nonzero function offsets, non-decl/non-string bases, and in initializer folding assume different function declarations have distinct addresses.
- The chunk ends after initializing `size0` and `size1` for the following object-start/object-end check.

The return contract visible here is `0` for known unequal independent of offsets, `1` for equal bases where offsets decide, and `2` for unknown.

## State And Dependencies

Global and contextual state used heavily in this chunk includes:

- Folding mode flags: `folding_initializer`, `folding_cxx_constexpr`, `in_gimple_form`, `optimize`, `flag_associative_math`, `flag_unsafe_math_optimizations`, `flag_syntax_only`, `flag_trapping_math`, `flag_signaling_nans`, `flag_rounding_math`, `flag_trapv`, `flag_delete_null_pointer_checks`, `flag_check_new`, and sanitizer flags.
- Target and type properties: endian macros, `BITS_PER_UNIT`, `UNITS_PER_WORD`, mode sizes, vector subparts, precision, overflow behavior, saturating types, signedness, pointer/reference types, alias-all pointers, and type sizes.
- GCC tree and gimple infrastructure: `tree` nodes, constructors, `VECTOR_CST`, `SSA_NAME_DEF_STMT`, range queries from `cfun`, `symtab_node`, `walk_tree`, `md5_ctx`, `hash_table`, and `hash_set`.
- Cross-file helper dependencies from GCC internals include native encoding/decoding, wide-int/poly-int arithmetic, generated match simplifiers, builtin folding, tree construction, operand equality, string/byte representation helpers, gimple statement predicates, and combined function classification.

## Risks And Edge Cases

- Native interpretation is target-layout sensitive. Endianness, sub-byte vector booleans, fixed-point host-size limits, floating round-trip preservation, and aggregate bit-field representatives all use conservative punts to avoid miscompiling constants.
- Many arithmetic transformations rely on type overflow semantics. The code distinguishes wrapping, undefined, and sanitized overflow, and emits strict-overflow warnings when a proof depends on undefined signed overflow.
- Floating transformations are guarded by NaN, signaling-NaN, signed-zero, infinity, trapping-math, unsafe-math, and associative-math flags. Removing or weakening those guards risks observable FP behavior changes.
- `fold_binary_loc` uses `goto` labels (`bit_rotate`, `associate`) shared by multiple cases. New transformations must avoid re-entering the same fold patterns indefinitely; several existing checks explicitly prevent no-op reassociation recursion.
- Pointer comparisons are delicate around weak symbols, null pointer checks, member-at-offset-zero patterns, function pointer offsets, value expressions in GENERIC, and pointer wrap warnings.
- Fold-checking deliberately ignores some mutable tree caches. Expanding that ignore list incorrectly could hide real input-tree mutation; shrinking it could create false failures from allowed lazy caches.
- Predicate recursion over SSA definitions is depth-limited to avoid quadratic behavior; proofs may intentionally miss deeper facts.
- `getbyterep` returns raw pointers into `STRING_CST` storage. Callers must respect reported lengths and NUL-termination constraints.

## Unresolved Cross-Chunk References

- The beginning of `native_interpret_int` is before line 8558, so its full handling of integer and bit-precise integer modes is outside this report.
- Many helpers called by folding logic are declared or defined outside this chunk, including `native_encode_expr`, `clear_type_padding_in_mask`, `fold_negate_expr`, `fold_truth_not_expr`, `fold_range_test`, `fold_truth_andor_1`, `merge_truthop_with_opposite_arm`, `extract_muldiv`, `split_tree`, `associate_trees`, `optimize_bit_field_compare`, `fold_plusminus_mult_expr`, `fold_to_nonsharp_ineq_using_bound`, `fold_cond_expr_with_comparison`, `twoval_comparison_p`, `eval_subst`, `fold_binary_op_with_conditional_arg`, `generic_simplify`, and `fold_builtin_call_array`.
- The end of `address_compare` is in the next chunk. This report covers base/equality classification but not the final size-based logic that decides whether one address is at the start of one object and another at the end of another object.
- Later vector permutation builder helpers after this range are not covered, although `fold_vec_perm` in this chunk depends on `vec_perm_indices`, `vec_perm_builder`, and `tree_to_vec_perm_builder`.
- Public declarations and callers in headers, match.pd-generated code, gimple folders, front ends, and later optimization passes are outside this slice; API consumers are inferred from names and comments visible here.
