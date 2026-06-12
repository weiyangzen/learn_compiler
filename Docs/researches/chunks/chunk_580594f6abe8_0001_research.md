# Chunk Research: chunk_580594f6abe8_0001

Source: `sources/gcc/gcc/simplify-rtx.cc`, lines 1-8356.

## Scope

This chunk contains the main RTL simplification engine for GCC up to the beginning of `simplify_const_vector_subreg`. It covers sign-bit predicates, constant-pool and MEM delegitimization helpers, generic simplify-and-generate wrappers, recursive RTX replacement, truncation folding, unary/binary/relational/ternary simplification, constant folding, vector-selection and vector-merge rewrites, and native target-memory encode/decode helpers used by subreg simplification. The range ends inside `simplify_const_vector_subreg`, so the vector constant subreg algorithm is only partially visible here.

## APIs and Entry Points

- Public or externally visible helpers in this range:
  - `mode_signbit_p(machine_mode, const_rtx)`
  - `val_signbit_p(machine_mode, unsigned HOST_WIDE_INT)`
  - `val_signbit_known_set_p(machine_mode, unsigned HOST_WIDE_INT)`
  - `val_signbit_known_clear_p(machine_mode, unsigned HOST_WIDE_INT)`
  - `avoid_constant_pool_reference(rtx)`
  - `delegitimize_mem_from_attrs(rtx)`
  - `simplify_replace_fn_rtx(rtx, const_rtx, rtx (*)(rtx, const_rtx, void *), void *)`
  - `simplify_replace_rtx(rtx, const_rtx, rtx)`
  - `reverse_rotate_by_imm_p(machine_mode, unsigned int, rtx)`
  - `simplify_const_unary_operation(enum rtx_code, machine_mode, rtx, machine_mode)`
  - `simplify_const_binary_operation(enum rtx_code, machine_mode, rtx, rtx)`
  - `simplify_const_relational_operation(enum rtx_code, machine_mode, rtx, rtx)`
  - `native_encode_rtx(machine_mode, rtx, vec<target_unit> &, unsigned int, unsigned int)`
  - `native_decode_vector_rtx(machine_mode, const vec<target_unit> &, unsigned int, unsigned int, unsigned int)`
  - `native_decode_int(const vec<target_unit> &, unsigned int, unsigned int, unsigned int)`
  - `native_decode_rtx(machine_mode, const vec<target_unit> &, unsigned int)`
- `simplify_context` methods implemented in this range:
  - `simplify_gen_binary`, `simplify_gen_unary`, `simplify_gen_ternary`, `simplify_gen_relational`
  - `simplify_truncation`
  - `simplify_unary_operation`, `simplify_unary_operation_1`
  - `simplify_byte_swapping_operation`, `simplify_associative_operation`
  - `simplify_logical_relational_operation`, `simplify_ior_with_common_term`
  - `simplify_binary_operation`, `simplify_binary_operation_series`, `simplify_distributive_operation`, `simplify_binary_operation_1`
  - `simplify_plus_minus`
  - `simplify_relational_operation`, `simplify_relational_operation_1`
  - `simplify_cond_clz_ctz`, `simplify_merge_mask`
  - `simplify_ternary_operation`
- Important file-local helpers include `neg_poly_int_rtx`, `unsigned_comparison_to_mask`, `mask_to_unsigned_comparison`, `comparison_to_mask`, `mask_to_comparison`, `relational_result`, `extract_ashift_operands_p`, `simplify_rotate_op`, `match_plus_neg_pattern`, `non_paradoxical_subreg_not_p`, `simplify_with_subreg_not`, `negated_ops_p`, `distributes_over_addition_p`, `simplify_plus_minus_op_data_cmp`, `plus_minus_operand_p`, `comparison_result`, and `simplify_const_vector_byte_offset`.

## State

- `simplify_context` carries simplification recursion/accounting state that is consumed here:
  - `assoc_count` is incremented by `simplify_associative_operation` and compared against `max_assoc_count` to avoid quadratic reassociation on very large expressions, especially from var-tracking.
  - `mem_depth` affects multiply/shift decisions: multiplication by power of two is converted to `ASHIFT` only when `mem_depth == 0`, while `ASHIFT` can be expressed as multiplication when simplifying memory-derived expressions.
- Global and target state heavily shapes legality:
  - Floating-point flags and mode predicates such as `HONOR_NANS`, `HONOR_SNANS`, `HONOR_SIGNED_ZEROS`, `HONOR_SIGN_DEPENDENT_ROUNDING`, `flag_unsafe_math_optimizations`, `flag_associative_math`, `flag_reciprocal_math`, `flag_rounding_math`, and `flag_trapping_math`.
  - Target and ABI controls such as `STORE_FLAG_VALUE`, `FLOAT_STORE_FLAG_VALUE`, `VECTOR_STORE_FLAG_VALUE`, `WORD_REGISTER_OPERATIONS`, `SHIFT_COUNT_TRUNCATED`, `BITS_BIG_ENDIAN`, `BYTES_BIG_ENDIAN`, `WORDS_BIG_ENDIAN`, `POINTERS_EXTEND_UNSIGNED`, `Pmode`, `ptr_mode`, and target hooks.
  - `cfun` is queried for `can_throw_non_call_exceptions` and optimization-for-speed costing.
  - `fixed_regs` and `global_regs` are used by `simplify_plus_minus` when deciding whether register-only plus rematerialization is acceptable.
- No local persistent data structures are introduced beyond stack arrays/builders. Most state mutation is allocation or annotation of new RTL nodes, e.g. preserving `SUBREG_PROMOTED_VAR_P` and `SUBREG_PROMOTED_SET` when replacing promoted subregs.

## Dependencies

This file depends on GCC RTL, target, arithmetic, and diagnostic infrastructure included at the top of the chunk:

- RTL shape and allocation: `rtl.h`, `emit-rtl.h`, `rtlanal.h`, `recog.h`, `rtx-vector-builder.h`.
- Target behavior and expansion metadata: `target.h`, `optabs.h`, `backend.h`, `flags.h`, `varasm.h`.
- Tree/MEM attributes and declaration metadata: `tree.h`, `memmodel.h`.
- Diagnostics and selftests are included, although selftests appear after this chunk.
- Numeric libraries and abstractions used throughout include `wide_int`, `poly_int`, `REAL_VALUE_TYPE`, fixed-point constants, machine modes, mode sizes/precisions, and endian-aware subreg helpers.

Key external functions/macros visible by use include `rtx_equal_p`, `copy_rtx`, `shallow_copy_rtx`, `shallow_copy_rtvec`, `gen_rtx_*`, `simplify_gen_subreg`, `lowpart_subreg`, `rtl_hooks.gen_lowpart_no_emit`, `subreg_lowpart_p`, `paradoxical_subreg_p`, `subreg_lowpart_offset`, `subreg_memory_offset`, `strip_offset`, `plus_constant`, `adjust_address_nv`, `replace_equiv_address_nv`, `targetm.delegitimize_address`, `get_pool_constant`, `get_pool_mode`, `get_inner_reference`, `convert_memory_address_addr_space_1`, `nonzero_bits`, `num_sign_bit_copies`, `truncated_to_mode`, `side_effects_p`, `may_trap_p`, `nonzero_address_p`, and vector helpers such as `vec_duplicate_p`, `vec_series_p`, `vec_series_lowpart_p`, and `vec_series_highpart_p`.

## Control Flow

The main simplification pattern is layered:

1. `simplify_gen_*` wrappers first call the corresponding `simplify_*_operation`; on failure they construct a raw RTL node, with commutative binary operands normalized.
2. Top-level simplifiers replace constant-pool MEM references via `avoid_constant_pool_reference`, try constant folding, then fall through to nonconstant algebraic rewrites.
3. Nonconstant simplifiers use `simplify_gen_*` recursively so that local transformations trigger further canonicalization without requiring callers to repeat the pipeline.
4. All transformations are guarded by mode class, target semantics, side-effect checks, and trap/rounding constraints.

`avoid_constant_pool_reference` handles direct `MEM` and `FLOAT_EXTEND` of a constant pool reference. It delegitimizes addresses through the target hook, strips integer offsets, accepts `LO_SUM`, verifies constant-pool symbols, and can extract subobjects from pooled constants via `simplify_subreg` when the MEM mode differs from the pool mode.

`delegitimize_mem_from_attrs` reconstructs a canonical static or TLS variable reference from MEM attributes when the MEM has a known offset and a usable `MEM_EXPR`. It handles inner references such as component, array, bit-field, real/imaginary, and view conversions, rejects unclear bit positions or dynamic offsets, and avoids rebuilding a MEM when the old and canonicalized address already match.

`simplify_replace_fn_rtx` is a recursive tree walker. It optionally invokes a callback for replacement, otherwise replaces occurrences of `old_rtx` with `copy_rtx(data)`. For known RTL classes it rebuilds through `simplify_gen_unary`, `simplify_gen_binary`, `simplify_gen_relational`, `simplify_gen_ternary`, `simplify_gen_subreg`, or address replacement, so replacement can expose further folding. For generic formats it lazily shallow-copies `rtx` and `rtvec` containers only when a child changes.

`simplify_truncation` concentrates truncation-specific legality. It folds truncations across zero/sign extensions, distributes safe truncations over plus/minus/mult, rewrites shift/extract patterns, recognizes subreg and MEM lowpart extraction, collapses nested truncates, and respects `TRULY_NOOP_TRUNCATION_MODES_P`, `truncated_to_mode`, word-register semantics, volatility, mode-dependent addresses, and endian offsets.

Unary simplification is split between `simplify_const_unary_operation` and `simplify_unary_operation_1`. Constant folding covers scalar integers, floats, vectors, polynomial integers, saturating conversions, count/bit operations, byte-swap/bitreverse, float/int conversions, and SNAN/rounding/trapping restrictions. Nonconstant unary rewrites cover double negation/not, De Morgan forms, comparison reversal, shift/rotate idioms, ABS positivity, popcount/parity invariants, bswap/bitreverse cancellation, nested extensions/truncations, promoted subregs, pointer extension canonicalization, widening multiplication, and vector duplicate/series promotion.

Binary simplification is the largest section. `simplify_binary_operation` enforces that relational codes are handled elsewhere, canonicalizes commutative operands, tries constant folding, calls `simplify_binary_operation_1`, then falls back to using dereferenced constant-pool operands when necessary. `simplify_binary_operation_1` implements algebra for:

- `PLUS`/`MINUS`: zero/negation identities, symbolic constants and poly-int offsets, multiply/shift coefficient combining with cost checks, rotate recognition, comparison/store-flag idioms, vector series, integral plus/minus reassociation, and guarded floating-point reassociation.
- `MULT`: multiply by -1/0/1, power-of-two shifts, floating constants, negation normalization, square of neg/abs, and associative reassociation under integer or unsafe FP semantics.
- `IOR`/`XOR`/`AND`: bit identities, common term folding, not/negated operand rewrites, distributive factoring, byte-swap commuting, rotate detection, bitfield extraction merging, subreg-of-not normalization, mask narrowing, comparison logic, and nonzero-bit elimination.
- Division/modulus: identities for 0, 1, -1, powers of two, FP reciprocal-math conversion, and preservation of side effects or non-call exceptions where needed.
- Shifts/rotates: zero shifts, zero operands, `SHIFT_COUNT_TRUNCATED`, target rotate-by-immediate reversal via optabs, rotate-as-bswap for 16-bit byte swaps, subreg/shift canonicalization, saturating shift endpoints, memory-depth shift-to-mult conversion, and CLZ comparison folding.
- Min/max and saturating arithmetic: extrema identities, same-operand identities, associative folding, and simple zero/one rules for saturating operations.
- Vector operations: `VEC_SERIES`, `VEC_SELECT`, and `VEC_CONCAT` constant folding, identity selections, low/high half extraction, nested select/concat simplification, select-of-subreg index adjustment, permutation composition, and vec-select concatenation merging.

`simplify_const_binary_operation` mirrors this for constants. It folds const vectors with `rtx_vector_builder`, scalar+vector combinations, scalar float arithmetic/bitwise/copysign with trap and rounding checks, wide integer operations including shifts, rotates, saturating arithmetic and highpart multiplies, and a limited set of polynomial integer operations.

`simplify_plus_minus` linearizes nested plus/minus/neg/not/CONST expressions into a bounded 16-entry array, repeatedly sorts and combines operands, folds constants, avoids infinite recursion on trivial `CONST` wrappers, and rebuilds a canonical tree. If no algebraic canonicalization happened, it still supports a register-only rematerialization path, excluding problematic fixed registers except global, frame, arg, and stack pointers.

Relational simplification uses a separate pipeline because operand mode matters. `simplify_relational_operation` chooses `cmp_mode`, tries `simplify_const_relational_operation`, canonicalizes constant zero placement, unwraps `COMPARE`, rejects nonzero `MODE_CC` comparisons, and calls `simplify_relational_operation_1`. The nonconstant relational pass handles compare-of-compare, unsigned overflow idioms around plus, zero/one/minus-one canonical comparisons, equality of plus/minus/xor/and/ior forms, bswap comparison commuting, popcount-zero tests, boolean comparison algebra, and comparison of relational results. Constant relational folding handles `COMPARE`, constant-pool operands, EQ/NE via subtraction when safe, NaN/ordered/unordered rules, same-operand comparisons, integer and float constant comparisons, range reasoning from `nonzero_bits` and sign-bit copies, nonzero addresses, IOR-with-constant sign facts, and ABS with zero.

Ternary simplification covers `FMA`, bit extraction, `IF_THEN_ELSE`, and `VEC_MERGE`. FMA only normalizes negation and operand order. Extract folding handles constant bitfields with endian-sensitive bit positions. IF_THEN_ELSE folds constant conditions, identical arms, conditional min/max-like equality cases, conditional neg-zero cases, vector mask inversion, CLZ/CTZ defined-at-zero idioms, and store-flag conditionals. VEC_MERGE folds full/empty masks, constant vector merges, operand/mask canonical ordering, nested merge elimination when a previous arm is unused, two-element merge-to-concat idioms, and recursive mask simplification through unary/binary/ternary vector expressions when safe from traps and side effects.

The native encode/decode helpers convert RTL constants to and from target memory images. They support scalar integers, floats, fixed-point constants, const vectors, vector bool sub-byte elements, target byte/word endian order, and `rtx_vector_builder` encodings. These helpers form the substrate for later subreg folding.

## Data and Algorithms

- Comparison masks model ordered/unordered relation sets with bit flags for `<`, `>`, `==`, and unordered. Unsigned comparison masks use a reduced ordered-only representation. Logical operations on comparisons then become bitwise operations on masks.
- Vector constants are handled through encoded patterns rather than always expanding every lane. The code distinguishes duplicate, stepped, and constant-length vectors and checks whether an operation preserves the encoding shape before using it.
- Subreg and memory-image code treats vector bool modes specially because elements can be smaller than a byte. It switches from byte offsets to bit offsets and packs/unpacks boolean elements according to target memory order.
- Many simplifications are deliberately expressed as canonical forms that downstream RTL combiner and recognizer patterns expect, such as `PLUS` for sign-bit XOR, `SIGN_EXTEND`/`ZERO_EXTEND` forms for extracted bitfields, `VEC_CONCAT` for two-lane vector merges, and rotate nodes for shift/or or shift/xor pairs.
- Cost-sensitive transforms use `set_src_cost` and `optimize_function_for_speed_p(cfun)` before replacing multiply/add trees with potentially more expensive forms.

## Risks and Edge Cases

- Floating-point folding is highly sensitive to NaNs, signaling NaNs, signed zeros, rounding modes, infinities, trapping math, composite modes, and unsafe/associative/reciprocal math flags. Several otherwise obvious identities are intentionally disabled in those modes.
- Side effects and traps are a recurring correctness boundary. The code preserves side effects by using expressions like `x & 0` in some zero-folds, and skips some vector merge simplifications when an unused arm may trap.
- `HOST_WIDE_INT` computability gates many mask/range optimizations. Wider-than-host modes often punt to avoid producing wrong masks or losing precision.
- Shift and rotate folding must respect `SHIFT_COUNT_TRUNCATED`; otherwise out-of-range counts return `NULL_RTX` rather than inventing target-specific behavior.
- `MODE_CC` values are mostly opaque; only limited `COMPARE ... 0` forms are simplified. Relational simplification must not assume a concrete condition-code representation.
- Constant-pool dereferencing can expose more folding but must preserve BLKmode, modes, offsets, target delegitimization, and subreg legality.
- `simplify_associative_operation` and `simplify_plus_minus` both have explicit recursion/size defenses. Removing or loosening them risks quadratic behavior or infinite recursion on large debug expressions or symbolic constants.
- Some transformations rely on pointer identity as well as structural equality. For example, several vector and bitfield patterns compare operands directly or with `rtx_equal_p`; changing allocation/copying behavior can affect match rates.
- Endian-sensitive code appears in truncation of extracts, shift-to-MEM extraction, native encode/decode, and vector subreg helpers. These paths are likely to need target matrix testing after changes.

## Unresolved Cross-Chunk References

- `simplify_const_vector_subreg` starts in this chunk but continues after line 8356. The visible portion computes output pattern counts and validates vector encoding, but the actual byte extraction, decode, and result construction are outside this range.
- `simplify_immed_subreg`, `simplify_context::simplify_subreg`, `simplify_context::simplify_gen_subreg`, `lowpart_subreg`, public `simplify_rtx`, and selftests appear after this chunk. Many calls in this chunk depend on their exact behavior.
- Several comments mention interactions with `simplify_shift_const`, combine, recognizer patterns, and target splitters, but those implementations are outside this file range.
- The chunk references target macros/hooks and optab handlers whose definitions live in target-specific backends and generated optab/insn data.
- Native encode/decode helpers are clearly intended for the later subreg simplification path; the full call graph is incomplete without the continuation after line 8356.

