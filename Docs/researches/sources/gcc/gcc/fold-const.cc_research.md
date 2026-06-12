# Research: sources/gcc/gcc/fold-const.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_af93a2a34cd0_0001: lines 1-8557
- chunk_c0f973c93a82_0002: lines 8558-16911
- chunk_a9f46b54010d_0003: lines 16912-18013

## Synthesized Findings

### chunk_af93a2a34cd0_0001 lines 1-8557

# Chunk Research: chunk_af93a2a34cd0_0001

Source path: `sources/gcc/gcc/fold-const.cc`  
Line range: 1-8557

## Scope

This chunk is the opening half of GCC's generic tree constant folder.  It establishes file-wide folding state, comparison encodings, overflow-warning deferral, constant arithmetic for integer/poly-int/real/fixed/complex/vector constants, conversion folding, expression equality and expression hashing, truth/comparison/range simplification helpers, multiplication/division extraction helpers, and the start of native byte encoding/decoding support for constants and initializers.  The chunk ends inside `native_interpret_int`, so native interpretation and later top-level `fold_*` dispatchers are cross-chunk.

## Visible APIs and Entry Points

- Global folding context:
  - `folding_initializer` enables initializer/manifestly-constant-evaluated folding behavior.
  - `folding_cxx_constexpr` marks C++ manifestly-constant-evaluated folding contexts where some optimizations must be avoided.
  - `comparison_code` is a bit encoding for GCC relational operators, used by comparison-combination logic.
- Location and diagnostic helpers:
  - `protected_set_expr_location_unshare(tree, location_t)` returns a copy with a new location where safe, avoiding in-place mutation of `SAVE_EXPR`, `TARGET_EXPR`, and `BIND_EXPR`.
  - `fold_defer_overflow_warnings`, `fold_undefer_overflow_warnings`, `fold_undefer_and_ignore_overflow_warnings`, `fold_deferring_overflow_warnings_p`, and `fold_overflow_warning` implement deferred `-Wstrict-overflow` reporting.
- Negation and arithmetic decomposition:
  - `negate_mathfn_p`, `may_negate_without_overflow_p`, `negate_expr`, and static helpers determine whether and how to rewrite `-expr` without changing overflow, signed-zero, rounding, or trapping semantics.
  - `split_tree` and `associate_trees` split/reassemble arithmetic expressions into variable, nonliteral constant, literal, and negative-literal pieces for reassociation.
- Constant arithmetic:
  - `wide_int_binop`, `poly_int_binop`, and `int_const_binop` evaluate integer and poly-int operations, including overflow status.
  - `const_binop(code, arg1, arg2)` and public overload `const_binop(code, type, arg1, arg2)` fold constants across integer, pointer-difference, real, fixed-point, complex, vector pack/unpack, vector series, and comparison operations.
  - `vector_const_binop` folds elementwise vector constants, including compact stepped vector encodings when the operation distributes over addition.
  - `const_unop` folds constant unary operations visible in this chunk, including conversions, view-conversions, negation, abs, bit-not, truth-not, real/imag extraction, vector unpack, and vector duplicate.
- Size and conversion APIs:
  - `size_int_kind`, `size_binop_loc`, and `size_diffop_loc` build/fold `sizetype` and `bitsizetype` arithmetic.
  - `int_const_convert`, `fold_convertible_p`, and `fold_convert_loc` implement middle-end conversion folding and construction of conversion/view-conversion trees.
  - Static conversion workers handle real-to-int, fixed-to-int, real-to-real, fixed-to-real, fixed-to-fixed, int-to-fixed, and real-to-fixed constant conversions.
- Comparison and truth folding:
  - `invert_tree_comparison`, `swap_tree_comparison`, `inverse_conditions_p`, and `combine_comparisons` canonicalize or merge relational operators.
  - `constant_boolean_node` returns scalar or vector truth constants in the requested type.
  - `invert_truthvalue_loc`, `omit_one_operand_loc`, `omit_two_operands_loc`, `simple_condition_p`, and static `fold_truth_not_expr`/`fold_invert_truthvalue` support truth folding while preserving side effects.
- Operand identity and hashing:
  - `operand_compare::operand_equal_p`, `operand_compare::hash_operand`, `operand_compare::verify_hash_value`, global `operand_equal_p`, and `inchash::add_expr` define semantic tree equality and matching hashes under `OEP_*` flags.
- Range and conditional folding:
  - `make_range_step`, `make_range`, `range_check_type`, `build_range_check`, `merge_ranges`, and static helpers represent and merge integer comparison ranges.
  - `fold_cond_expr_with_comparison`, `fold_range_test`, `merge_truthop_with_opposite_arm`, and `fold_truth_andor_1` lower conditionals/truth operations into `MIN_EXPR`, `MAX_EXPR`, `ABS_EXPR`, range checks, or merged comparisons when safe.
  - `fold_binary_op_with_conditional_arg`, `fold_real_zero_addition_p`, `fold_div_compare`, `tree_swap_operands_p`, `fold_to_nonsharp_ineq_using_bound`, and `fold_plusminus_mult_expr` provide targeted algebraic simplifications used by later folding dispatch.
- Native representation APIs:
  - `native_encode_wide_int`, `native_encode_real`, `native_encode_expr`, `native_encode_initializer`, and `find_bitfield_repr_type` are public byte-encoding helpers declared in `fold-const.h`.
  - Static encoding workers cover integer, fixed, complex, vector, string, and zero constructor constants.
  - `native_interpret_int` begins at the chunk end and is incomplete here.

## Control Flow

The first visible control-flow cluster handles folding context and diagnostics.  Callers can enter a deferral region with `fold_defer_overflow_warnings`; folding routines call `fold_overflow_warning` when a transform relies on undefined signed overflow; `fold_undefer_overflow_warnings` either emits the stored warning at a statement/input location or discards it.  The implementation stores only one pending message and keeps the most severe requested warning level.

Negation flow starts with `negate_expr_p`, which classifies constants, `BIT_NOT_EXPR`, `NEGATE_EXPR`, complex/vector constants, `PLUS_EXPR`, `MINUS_EXPR`, `MULT_EXPR`, division, float-extension conversions, odd math calls, and sign-bit right shifts.  `fold_negate_expr_1` performs the corresponding rewrite, and `negate_expr` falls back to a `NEGATE_EXPR` node if no cheaper form exists.  These paths explicitly check signed overflow, sanitizers, unsigned wrapping, signed zero, sign-dependent rounding, trapping math, and math-function oddness.

Constant arithmetic flows through `const_binop`.  Integer/poly-int inputs dispatch to `int_const_binop`; real constants use `real_arithmetic` and refuse folds that would change trapping, signaling-NaN, overflow, or rounding behavior; fixed constants use fixed-point arithmetic and carry overflow flags; complex constants either recurse on scalar parts or use MPC helpers for complex float multiply/divide; vector constants fall into `vector_const_binop`.  The typed overload handles comparison folding through `fold_relational_const` and special vector constructors/pack/unpack operations that need the result type.

Conversion folding uses `fold_convert_loc` as the public constructor.  It first tries `fold_convert_const` for constant inputs, then emits the appropriate tree operation: `NOP_EXPR`, `FLOAT_EXPR`, `FIXED_CONVERT_EXPR`, `COMPLEX_EXPR`, `REALPART_EXPR`, `VIEW_CONVERT_EXPR`, or `ADDR_SPACE_CONVERT_EXPR`.  For complex-to-complex conversions it saves the source expression before extracting real and imaginary parts.  For void conversions it calls `fold_ignored_result` before building the final no-op conversion.

Comparison flow maps GCC `tree_code` comparisons into `comparison_code` bit masks.  `combine_comparisons` ANDs or ORs the masks and then maps them back, with special handling for non-NaN modes and trapping NaN modes.  For short-circuit truth operations it verifies that a merged comparison would not introduce a spurious floating-point trap.  `invert_tree_comparison` similarly refuses unsafe inversions for trapping floating comparisons.

Operand equality flow is implemented as a class so callers can override valueization.  `operand_compare::operand_equal_p` first optionally verifies hash compatibility, strips location wrappers and permitted conversions, rejects incompatible types/address spaces, and then compares many tree classes structurally.  Constants compare by value, declarations generally by identity/name depending on flags, references include offsets/fields, calls include callee and arguments under side-effect rules, and `OEP_*` flags tune address comparisons, bitwise identity, wrapv assumptions, lexicographic statement comparison, side-effect matching, and pure-call equivalence.  `hash_operand` mirrors these equivalence rules, including canonical handling for commutative operations and swappable comparisons.

Truth and range folding starts with side-effect and simplicity checks.  `fold_truth_not_expr` applies De Morgan rewrites, comparison inversion, conditional-arm inversion, compound-expression handling, and `BIT_AND_EXPR & 1` special cases.  `make_range` and `make_range_step` parse comparisons into an in/out range plus low/high bounds; `merge_ranges` combines adjacent, overlapping, subset, complement, and wraparound ranges; `build_range_check` emits the canonical unsigned subtraction comparison when profitable.  `fold_range_test` ties these together for `&&`, `||`, and their short-circuit forms while avoiding unconditional side effects.

Arithmetic extraction flow is handled by `extract_muldiv` with a recursion-depth guard and `extract_muldiv_1`.  It tries to push a multiply/divide/modulus by constant through constants, conversions, negation/absolute value, min/max, shifts, plus/minus, multiplies, and divisions.  It only applies transformations when overflow, sign, division rounding, and modulo semantics remain valid, and it reports when a result relies on undefined signed overflow through `strict_overflow_p`.

Native encoding begins with scalar encoders, then aggregates.  `native_encode_expr` dispatches by tree code to integer, real, fixed, complex, vector, string, or zero-constructor encoders.  `native_encode_initializer` is broader: it strips nops/view/non-lvalue wrappers, encodes general array and record constructors, supports partial byte ranges through `off`, supports dry runs with `ptr == NULL`, and optionally updates a mask to distinguish initialized bytes/bits from padding or absent fields.  Record handling includes flexible array members, integral bit-fields, representative integer types, byte-order adjustments, and partial-overlap copying.

The chunk ends after `native_interpret_int` computes the number of bytes for integer and `_BitInt` target modes.  Its buffer-to-tree reconstruction and the rest of native interpretation continue after line 8557.

## State and Data Structures

- `folding_initializer` and `folding_cxx_constexpr` are process-global mode flags used by this file and exposed through `fold-const.h`.
- `fold_deferring_overflow_warnings`, `fold_deferred_overflow_warning`, and `fold_deferred_overflow_code` are static state for one nested overflow-warning deferral stack.  Nested deferrals are counted, but only a single pending warning message/code is retained.
- `comparison_code` is a 4-bit truth-table-like encoding of ordered/unordered relational outcomes.  It allows comparison combinations to be implemented as bitwise AND/OR.
- `default_compare_instance` is the global `operand_compare` used by `operand_equal_p` and `inchash::add_expr`.
- `tree_vector_builder` is used repeatedly to preserve compact vector encodings when folding unary/binary vector constants.
- Range logic passes range state through `(in_p, low, high)` triples, where missing bounds model type minima/maxima and inversion models outside-of-range tests.
- Native encoding operates on target-layout byte buffers and optional masks.  It relies on `TYPE_SIZE_UNIT`, `DECL_FIELD_OFFSET`, `DECL_FIELD_BIT_OFFSET`, `DECL_BIT_FIELD_REPRESENTATIVE`, `TYPE_VECTOR_SUBPARTS`, endian macros, machine modes, and target `_BitInt` metadata.
- `extract_muldiv` uses a static recursion-depth counter to bound recursive arithmetic search.

## Dependencies and Integration Points

- The file is deeply tied to GCC tree internals from `tree.h`, `fold-const.h`, `tree-vector-builder.h`, `wide-int`, `real.h`-style APIs, and tree code classification macros such as `CONSTANT_CLASS_P`, `COMPARISON_CLASS_P`, `CONVERT_EXPR_P`, `TREE_CODE_CLASS`, and `TYPE_OVERFLOW_*`.
- It calls target and language hooks, including `targetm.c.bitint_type_info`, `lang_hooks.types.type_for_mode`, `lang_hooks.types.type_for_size`, and `lang_hooks.decls.global_bindings_p`.
- Floating and complex folding depends on `real_arithmetic`, `real_convert`, `real_to_target`, `do_mpc_arg2`, `mpc_mul`, `mpc_div`, floating-mode predicates, and global math flags such as `flag_trapping_math`, `flag_rounding_math`, `flag_signaling_nans`, `flag_associative_math`, and `flag_unsafe_math_optimizations`.
- Warning behavior integrates with GCC diagnostics through `warning`, `warning_at`, `warning_suppressed_p`, `issue_strict_overflow_warning`, `gimple_location`, and `OPT_Wstrict_overflow`.
- Range and truth optimizations depend on optimization context and instrumentation flags: `cfun`, `optimize_function_for_speed_p`, `BRANCH_COST`, `param_logical_op_non_short_circuit`, and `sanitize_coverage_p`.
- Equality/hashing supports users throughout the middle end; `fold-const.h`, `tree-hash-traits.h`, vector builders, matchers, predicate analysis, ASan, RTL emission, and many optimizers call `operand_equal_p` or `inchash::add_expr`.
- Native encoding is the front half of a convert-between-tree-and-target-memory contract shared with later `native_interpret_expr`, view-conversion folding, constant-string/vector reads, and initializer handling.

## Risks and Edge Cases

- Overflow semantics are central and fragile.  Many transforms are only valid for wrapping types, undefined-overflow types, or nonsanitized signed overflow.  Incorrectly widening, stripping conversions, or distributing multiplication can introduce or hide undefined behavior.
- Floating-point folding has multiple blockers: signaling NaNs, trapping invalid/divide-by-zero/overflow exceptions, current rounding mode, signed zero, composite modes, infinities, and NaN payload/signaling quieting.  Rewrites that are algebraically true can still be invalid under GCC flags.
- `fold_undefer_overflow_warnings` retains a single pending warning, so nested callers must understand that multiple candidate warnings collapse to one most-severe message.
- `negate_expr_p` and `fold_negate_expr_1` must stay synchronized.  The contract says `fold_negate_expr_1` should succeed whenever `negate_expr_p` says negation is cheap; violating that creates missed folds or unexpected fallback nodes.
- `operand_equal_p` is intentionally not ordinary runtime equality.  It often means same instantaneous tree value, may compare declarations by identity, and refuses side-effecting expressions unless flags permit.  Misusing it across statements or with wrong `OEP_*` flags can create invalid commoning or missed aliases.
- Hash verification assumes `hash_operand` mirrors `operand_equal_p`.  Special cases such as `OEP_ASSUME_WRAPV`, declaration-name comparisons, address-of comparisons, commutative operations, and builtins are easy to desynchronize.
- Range construction models missing bounds and inversions with null trees and boolean flags.  Adjacent/wraparound cases, unsigned pointer/integer successor/predecessor operations, and strict-overflow warning propagation are easy to break.
- `fold_range_test` may replace short-circuit operations with non-short-circuit operations only when operands are simple or saved safely.  A wrong simplicity/trapping decision can make side effects or traps unconditional.
- Native encoding is highly target-layout-sensitive.  `_BitInt`, PDP-endian limitations, vector boolean sub-byte packing, wide strings, partial offsets, flexible array members, bit-field representative selection, and mask updates each have explicit failure paths.
- `native_encode_fixed` appears to require `TYPE_PRECISION (i_type) == total_bytes`; because `total_bytes` is bytes while `type_for_size` receives bits, this condition is suspicious in isolation and should be checked against adjacent chunks/history before modification.
- The chunk boundary cuts `native_interpret_int` mid-function, so conclusions about encode/decode symmetry cannot be finalized from this chunk alone.

## Unresolved Cross-Chunk References

- The main public folding dispatchers are only prototyped or referenced here.  `fold_unary_loc`, `fold_unary_ignore_overflow_loc`, `fold_truth_andor`, `fold_binary_loc`, `fold_ternary_loc`, `fold`, `fold_init`, and the `fold_build*` wrappers are defined after this chunk.
- Constant helpers declared at the top but defined later include `fold_negate_const`, `fold_not_const`, `fold_relational_const`, and `fold_view_convert_expr`.  This chunk calls them but does not expose their full behavior.
- Native interpretation continues after line 8557: `native_interpret_int`, fixed/real/complex/vector interpretation, `native_interpret_expr`, aggregate interpretation, byte shifting, and view-conversion folding are not complete here.
- Later nonzero/nonnegative/finite/NaN analysis functions are referenced by this chunk, including `tree_expr_maybe_signaling_nan_p`, `tree_expr_maybe_real_minus_zero_p`, `tree_expr_nonzero_p`, and related predicates.
- Address/pointer helpers such as `fold_build_addr_expr*`, `fold_indirect_ref*`, pointer difference, byte representation helpers, and `tree_nonzero_bits` are outside this line range.
- `multiple_of_p` is used by `extract_muldiv_1` but defined later, so divisibility reasoning is only visible through calls.
- The file's selftests and checksum/debug helpers are outside this chunk.


### chunk_c0f973c93a82_0002 lines 8558-16911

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


### chunk_a9f46b54010d_0003 lines 16912-18013

# Chunk Research: chunk_a9f46b54010d_0003

Source path: `sources/gcc/gcc/fold-const.cc`
Line range: 16912-18013

## Scope Notes

This chunk covers the final part of `address_compare`, the complete exported helper `ctor_single_nonzero_element`, and the `#if CHECKING_P` selftest namespace for fold-const behavior through the end of the file.

The range starts mid-function: `address_compare` begins before this chunk at line 16814. The visible portion is the object-size/string-tail-merge and constexpr/integer-comparison decision tail. Lines 17043-18013 are compiled only in checking builds because they are inside `#if CHECKING_P`.

## APIs

- `address_compare(tree_code code, tree type, tree op0, tree op1, tree &base0, tree &base1, poly_int64 &off0, poly_int64 &off1, bool generic)`: only its tail is visible here. It returns `0` for known unequal addresses, `1` for known same bases whose comparison reduces to offset comparison, and `2` for unknown or unsafe cases. This chunk handles object-size checks, one-past/beginning ambiguity, C++ constexpr behavior, string literal tail merging, pointer-versus-integer comparison rules, and final adjacency assumptions.
- `ctor_single_nonzero_element(const_tree t)`: exported by `fold-const.h`. Returns the unique non-zero initializer element in a `CONSTRUCTOR`, or `NULL_TREE` if the input is not a constructor, contains no non-zero element, or contains more than one non-zero element.
- `selftest::assert_binop_folds_to_const(tree lhs, enum tree_code code, tree rhs, tree constant)`: checking-only assertion helper that verifies `fold_build2` returns a specific constant tree pointer.
- `selftest::assert_binop_folds_to_nonlvalue(tree lhs, enum tree_code code, tree rhs, tree wrapped_expr)`: checking-only assertion helper that verifies folding produces a `NON_LVALUE_EXPR` wrapping a given expression.
- `selftest::test_arithmetic_folding()`: checks simple arithmetic identities for addition, subtraction, and multiplication on scalar integer trees.
- `selftest::test_operand_equality::test()`: checks `operand_equal_p` behavior for signed/unsigned casts and arithmetic under `OEP_ASSUME_WRAPV` versus strict equality.
- `selftest::test_fold_vec_perm_cst::*`: a checking-only test namespace for `fold_vec_perm_cst` and its VLA vector-constant mask validation. It defines vector builders, result validators, and targeted test functions for all supported simple VLA integer vector modes and mixed VNx4SI/V4SI cases.
- `selftest::test_vector_folding()`: checks vector equality/inequality folds that return scalar booleans.
- `selftest::test_vec_duplicate_folding()`: verifies `fold_unary(VEC_DUPLICATE_EXPR, ...)` matches a vector constant built from a scalar value.
- `selftest::fold_const_cc_tests()`: checking-only test entry point called from GCC selftest infrastructure. It runs the arithmetic, vector, vector-duplicate, vector-permutation, and operand-equality tests.

## Control Flow

The visible tail of `address_compare` first computes `size0` and `size1` for the two already-discovered bases. `STRING_CST` bases use `TREE_STRING_LENGTH` after validating constant offsets, `FUNCTION_DECL` bases are treated as size 1, and other declarations use `DECL_SIZE_UNIT` only if it fits a `poly_int64`. Invalid or nonrepresentable sizes move `equal` back to the conservative `2` state.

If the bases are known distinct (`equal == 0` from the earlier part of the function), the function detects the ambiguous case where one pointer may refer to the start of one object while the other may refer to one-past-the-end of another. It punts by setting `equal = 2`, then recovers to `0` if the offsets are known equal and either non-zero or both object sizes are known non-zero. This keeps non-adjacent distinct-object comparisons foldable while preserving cases where language rules or object adjacency make equality unspecified.

For C++ constant-expression folding, the function returns immediately when the comparison is unsafe or unknown after the object-boundary analysis. For two string literals, it performs byte comparisons from and before the pointed-to offsets. If suffix and preceding bytes make tail merging possible, it returns `2`; otherwise it returns `0` because the pointers must differ. After string handling, C++ constexpr mode returns `0` for remaining distinct-object cases.

For non-constexpr mode, pointer-typed comparisons are not folded based on adjacent-object assumptions and return `0` only for the known distinct case. Integral comparisons of addresses apply extra assumptions: string literals are not adjacent to variables, and automatic variables are not adjacent to globals. If neither assumption applies, the function returns the current `equal` value.

`ctor_single_nonzero_element` is linear. It rejects non-`CONSTRUCTOR` inputs, iterates `CONSTRUCTOR_ELTS` with `vec_safe_iterate`, ignores elements for which `integer_zerop` or `real_zerop` is true, remembers the first non-zero value, and returns `NULL_TREE` on the second non-zero value.

The selftest block is organized as a dispatcher plus independent suites. Arithmetic and vector scalar-boolean tests construct trees, call the public folding builders, and assert folded results. Operand-equality tests build paired expressions that differ by signedness conversions and verify which comparisons become equal only when wrapping signed overflow is assumed.

The vector permutation tests follow a reusable pattern: build randomized `VECTOR_CST` inputs, construct a `vec_perm_builder` mask, create `vec_perm_indices`, call `fold_vec_perm_cst`, then validate either the folded result elements or a `NULL_TREE` result plus diagnostic `reason`. The top-level `test_fold_vec_perm_cst::test()` walks all integer vector machine modes, filters to supported simple VLA sizes, runs tests gated by the minimum constant coefficient of `GET_MODE_NUNITS`, and separately runs mixed VLA/VLS VNx4SI and V4SI tests if both modes are available.

`fold_const_cc_tests()` is the only non-static symbol in the selftest block. It calls the visible selftest suites in a fixed order; external selftest code calls this function under `CHECKING_P`.

## State Mutations

- `address_compare` mutates its reference outputs indirectly through earlier setup outside this chunk (`base0`, `base1`, `off0`, `off1`) and in this visible tail mutates only local `size0`, `size1`, and `equal` before returning a classification.
- `ctor_single_nonzero_element` has no persistent side effects. It reads constructor vector contents and returns an existing `tree` value pointer.
- The selftests allocate temporary tree nodes and declarations through GCC tree-building APIs such as `create_tmp_var_raw`, `build_int_cst`, `build_vector_type`, `build_vector_type_for_mode`, `tree_vector_builder`, `fold_build1`, `fold_build2`, `fold_convert`, and `build_vector_from_val`.
- `build_vec_cst_rand` consumes the C library pseudo-random generator via `rand()`, so individual generated vector elements vary by test run unless the global selftest harness fixes the seed. The tests are mostly property-shaped, but one PR111648 case explicitly tolerates accidental natural stepped sequences.
- Vector permutation tests instantiate and mutate local `tree_vector_builder` and `vec_perm_builder` objects via `quick_push`; result builders and canonicalization happen inside `fold_vec_perm_cst` in an earlier part of the file.
- Assertions use GCC selftest macros (`ASSERT_TRUE`, `ASSERT_FALSE`, `ASSERT_EQ`, `ASSERT_NE`) and can abort/fail the checking build's selftest run, but they do not change production compiler state.
- `test_fold_vec_perm_cst::test()` observes target state through `targetm.vector_mode_supported_p` and `targetm.vectorize.preferred_simd_mode`; it does not alter target hooks.

## Dependencies

This chunk depends on GCC tree and poly-int primitives used throughout `fold-const.cc`: `tree`, `const_tree`, `tree_code`, `poly_int64`, `poly_uint64`, `HOST_WIDE_INT`, `TREE_CODE`, `TREE_TYPE`, `TREE_OPERAND`, `STRING_CST`, `FUNCTION_DECL`, `CONSTRUCTOR`, `INTEGER_CST`, `VECTOR_CST`, `DECL_SIZE_UNIT`, `TREE_STRING_LENGTH`, `TREE_STRING_POINTER`, `CONSTRUCTOR_ELTS`, `VECTOR_CST_*`, `TYPE_VECTOR_SUBPARTS`, `GET_MODE_*`, and mode iteration macros.

The visible `address_compare` tail depends on earlier work in the same function and earlier chunks: base extraction via `get_addr_base_and_unit_offset`, MEM_REF offset adjustment, symbol-table address equivalence, previous assignment to `equal`, `folding_cxx_constexpr`, `folding_initializer`, and the caller's interpretation of the `0`/`1`/`2` result.

The object-size and equality logic uses helper predicates and conversions including `tree_fits_poly_int64_p`, `tree_to_poly_int64`, `maybe_eq`, `known_eq`, `known_ne`, `INTEGRAL_TYPE_P`, `is_global_var`, `DECL_P`, and the C library `memcmp`.

`ctor_single_nonzero_element` depends on constructor-vector iteration (`vec_safe_iterate`) and zero predicates (`integer_zerop`, `real_zerop`). Its declaration is in `sources/gcc/gcc/fold-const.h`.

The selftests depend on fold/build APIs and global tree nodes defined elsewhere: `fold_build1`, `fold_build2`, `fold_convert`, `fold_unary`, `operand_equal_p`, `build_zero_cst`, `build_one_cst`, `build_int_cst`, `build_index_vector`, `build_vector_type`, `build_vector_type_for_mode`, `build_vector_from_val`, `wide_int_to_tree`, `vector_cst_elt`, `integer_nonzerop`, `integer_type_node`, `unsigned_type_node`, `long_long_integer_type_node`, `boolean_type_node`, `ssizetype`, and `ssize_int`.

The vector-permutation selftests specifically target `fold_vec_perm_cst` and, through its `reason` output, `valid_mask_for_fold_vec_perm_cst_p`, both defined earlier in `fold-const.cc`. They rely on exact reason strings such as `"cannot divide selector element by arg len"`, `"step is not multiple of npatterns"`, `"not a natural stepped sequence"`, and `"crossed input vectors"`.

External selftest linkage is through `sources/gcc/gcc/selftest.h` and `sources/gcc/gcc/selftest-run-tests.cc`, where `fold_const_cc_tests()` is declared and called in checking builds.

## Risks And Edge Cases

- The chunk starts after `address_compare` has already determined bases, offsets, and the initial `equal` state. Any research or edits limited to this chunk cannot fully validate the meaning of `equal == 0/1/2` without the preceding function body.
- `address_compare` deliberately returns conservative `2` for several cases: out-of-bounds string offsets, nonrepresentable declaration sizes, possible start/end adjacency, non-zero function offsets handled just before this chunk, and possible string-literal tail merging. Over-folding any of these could miscompile pointer comparisons or break C++ constexpr diagnostics.
- The string-tail-merge check compares bytes after the pointer and then bytes before the pointer up to the smaller offset. It assumes GCC's string literal merging model; target or front-end changes to string pooling could affect the safety of returning `0` versus `2`.
- In constexpr mode, unsafe pointer comparisons return before the non-constexpr integer-address assumptions. This is intentional because C++ constant evaluation has stricter unspecified-behavior handling than ordinary folding.
- The comment at lines 16955-16957 says "both sizes are no zero"; it appears to mean "non-zero." The code uses `known_ne(size0, 0) && known_ne(size1, 0)`.
- `ctor_single_nonzero_element` treats only integer and real zeros as zero. Other zero-like constant forms, aggregate zeros, complex zeros, or vector zeros are not classified by this helper unless `integer_zerop` or `real_zerop` handles them.
- `ctor_single_nonzero_element` returns `NULL_TREE` both for no non-zero element and for multiple non-zero elements, so callers cannot distinguish those cases from the return value alone.
- The selftests use `rand()` for vector contents. Most tests assert structural properties independent of exact values, but the PR111648 test documents that random inputs can accidentally form a natural stepped sequence and therefore may not always exercise the failure path.
- Several vector tests assert exact diagnostic `reason` strings from `fold_vec_perm_cst` internals. Renaming reason text without updating tests will fail checking builds even if behavior is semantically unchanged.
- `is_simple_vla_size` accepts only non-constant sizes of form `C + Cx` with power-of-two `C` and no higher coefficients. Targets with other VLA encodings are intentionally skipped by these tests, so coverage is partial.
- Mixed VNx4SI/V4SI tests are conditional on discovering both modes and target support. Architectures without those modes will not run that coverage.
- `test_vec_duplicate_folding` uses `targetm.vectorize.preferred_simd_mode`; if the preferred mode is not vector-like, `GET_MODE_NUNITS` may be 1 and the test still expects folding to match `build_vector_from_val`.

## Unresolved Cross-Chunk References

- The start of `address_compare` is outside this chunk. It defines the function contract, SSA unwrapping, base/offset extraction, `MEM_REF` handling, `generic` behavior, symtab address equality, and the initial `equal` classification used at line 16912.
- Callers of `address_compare` in pattern folding and GIMPLE/GENERIC simplification are outside this chunk; they determine whether return values `0`, `1`, and `2` become folded comparisons or punts.
- `fold_vec_perm_cst` and `valid_mask_for_fold_vec_perm_cst_p` are defined earlier around lines 10489-10605. The selftests here describe and enforce their behavior but do not contain the implementation under test.
- The vector constant canonicalization performed by `tree_vector_builder::build` and `fold_vec_perm_cst` is external to this chunk; validators intentionally allow fewer actual encoded elements than expected in VLA results.
- Declarations and broader uses of `ctor_single_nonzero_element` are outside this chunk. Repository search in this checkout shows only its declaration in `fold-const.h` and its definition here, but generated files or downstream branches could call it.
- The selftest harness, seeding policy for `rand()`, assertion behavior, and the call site for `fold_const_cc_tests()` are outside this chunk in GCC's selftest infrastructure.
- Target hook behavior for vector mode discovery/support is outside this file; it controls which vector permutation cases actually execute on a given build target.

