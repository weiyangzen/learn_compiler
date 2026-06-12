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
