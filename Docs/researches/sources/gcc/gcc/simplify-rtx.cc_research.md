# Research: sources/gcc/gcc/simplify-rtx.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_580594f6abe8_0001: lines 1-8356
- chunk_7d4bd8135116_0002: lines 8357-9902

## Synthesized Findings

### chunk_580594f6abe8_0001 lines 1-8356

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



### chunk_7d4bd8135116_0002 lines 8357-9902

# Chunk Research: chunk_7d4bd8135116_0002

Source path: `sources/gcc/gcc/simplify-rtx.cc`
Line range: 8357-9902

## Scope

This chunk covers the tail of constant-vector subreg re-encoding, the full constant immediate subreg helper, the main `simplify_context::simplify_subreg` implementation, helper wrappers for generated subregs and vector selects, the top-level `simplify_rtx` dispatcher, and the `CHECKING_P` selftests at the end of the file.

The source range starts in the middle of `simplify_const_vector_subreg`, so its signature and earlier setup are cross-chunk context. The visible tail validates output vector pattern shape, byte-encodes the requested source region, and decodes it into the outer vector mode. The range then ends at the file's `#endif /* CHECKING_P */`.

## APIs And Entry Points

`simplify_const_vector_subreg(machine_mode outermode, rtx x, machine_mode innermode, unsigned int first_byte)` is partially visible. Lines 8357-8384 finish its output encoding decision: it checks that the output element count is compatible with `out_npatterns`, falls back to direct per-element encoding when a constant-length result would otherwise overrun, encodes bytes with `native_encode_rtx`, and reconstructs a vector with `native_decode_vector_rtx`.

`simplify_immed_subreg(fixed_size_mode outermode, rtx x, machine_mode innermode, unsigned int first_byte)` handles constant scalar, floating, fixed, and vector subregs through target-byte encoding. It special-cases `MODE_CC` plus `CONST_INT`, handles paradoxical subregs by padding with sign or zero filler, decodes with `native_decode_rtx`, and for floating outputs performs a round-trip byte check before accepting the result.

`simplify_context::simplify_subreg(machine_mode outermode, rtx op, machine_mode innermode, poly_uint64 byte)` is the central simplifier for `SUBREG`. It returns a simplified `rtx` or `NULL_RTX`. It asserts valid non-`VOIDmode`/non-`BLKmode` modes, rejects offsets that are not multiples of outer size or are outside the inner object, then applies a long sequence of constant, nested-subreg, register, memory, concat, vector, integer, and logic simplifications.

`simplify_context::simplify_gen_subreg(...)` wraps `simplify_subreg`; if no fold exists, it constructs a `SUBREG` only when `validate_subreg` accepts it. It intentionally refuses to generate a new `SUBREG` for already nested `SUBREG`, `CONCAT`, and constant operands when simplification failed.

`simplify_context::lowpart_subreg(...)` is a convenience wrapper for a lowpart subreg using `subreg_lowpart_offset`.

`simplify_context::simplify_gen_vec_select(rtx op, unsigned int index)` creates a scalar `VEC_SELECT` for a vector element. It first tries to represent a lowpart select as a subreg, otherwise builds a one-element `PARALLEL` index vector.

`simplify_rtx(const_rtx x)` is the general dispatcher. It routes unary, binary, ternary/bitfield, relational, `SUBREG`, and `LO_SUM` expressions to the relevant simplification routines. It also canonicalizes commutative operands before binary simplification.

Under `#if CHECKING_P`, the chunk defines selftest helpers and test cases: `make_test_reg`, scalar integer operation tests, extension/truncation tests, comparison tests, vector duplicate/series/merge/rotate/subreg tests, `simplify_const_poly_int_tests`, and the file-level `simplify_rtx_cc_tests()`.

## Control Flow

The visible `simplify_const_vector_subreg` tail first requires that the output mode's number of units be a multiple of the computed output pattern count. For fixed-width output vectors, it can recover from an invalid or oversized pattern encoding by using one element per pattern; for variable-width cases that fail the multiple check, it returns `NULL_RTX`. It then computes byte-buffer size, encodes the subreg window from `x`, and decodes those bytes as an output vector.

`simplify_immed_subreg` follows a strict encode/decode path. For normal subregs it encodes `inner_bytes` from `x` directly. For paradoxical subregs, it must know the inner size, chooses a filler byte based on signed negativity of scalar integer constants, prepends any big-endian leading bytes, encodes the inner value, then appends trailing filler bytes. Floating results are accepted only if re-encoding the decoded float reproduces the exact original bytes, avoiding noncanonical or lossy floating reinterpretations.

`simplify_subreg` is ordered from cheap and structural folds toward more specialized transforms:

- Initial guards reject invalid sizes/offsets and identity subregs return `op`.
- `CONST_VECTOR` byte offsets are normalized through `simplify_const_vector_byte_offset`.
- Vector duplicate subregs fold either to a duplicated outer vector or to the duplicated scalar element.
- Constant operands go through `simplify_const_vector_subreg` for vector outputs or `simplify_immed_subreg` for fixed-size outputs.
- Nested `SUBREG` is collapsed by computing memory offsets through both layers, rejecting unknown or invalid relationships, handling paradoxical final subregs specially, recursively simplifying, and finally generating a validated combined subreg while preserving promotion metadata when safe.
- Hard registers are simplified by mapping the subreg to a final hard register number with `simplify_subreg_regno`; lowpart transformations propagate `ORIGINAL_REGNO`.
- Eligible `MEM` operands become adjusted memory references with `adjust_address_nv`, provided the address is not mode-dependent, volatile splitting is acceptable, alignment is sufficient, and the transformation is not widening.
- `CONCAT` and `VEC_CONCAT` choose the containing half, reject straddling subregs, and recurse into that part.
- A `VEC_MERGE` with a constant mask can be reduced to a subreg of operand 0 when the selected element is known to come from operand 0.
- High subregs of `ZERO_EXTEND` can fold to zero; selected `ASHIFT` cases fold lowparts to zero or recover the original zero-extended source from a highpart.
- Integer logic subregs distribute through `NOT`, `AND`, `IOR`, and `XOR` when the result is word mode or a non-narrowing same-word-count transformation.
- Lowpart scalar integer subregs handle `CONST_POLY_INT` and truncation simplification.
- Integer-to-noninteger narrowing tries an equivalent integer outer mode first, then bitcasts via `lowpart_subreg`.
- Vector comparisons can be regenerated in the outer vector mode if element count and element size are unchanged.
- Non-paradoxical logic ops with constant masks can drop one operand when the constant subreg is all ones or zero.

`simplify_rtx` dispatches by `GET_RTX_CLASS`. Most classes delegate immediately; `RTX_COMM_ARITH` optionally swaps operands before falling through to binary handling. `RTX_EXTRA` only handles `SUBREG`, while `RTX_OBJ` only folds `(lo_sum (high FOO) FOO)` to `FOO`.

The selftests are straightforward assertion-driven control flow. `test_scalar_ops` iterates all scalar integer modes except `BImode`, then tests selected mode combinations. `test_vector_ops` iterates all vector modes, runs duplicate and merge tests for all vector modes, and runs series/subreg/rotate tests for integer vectors with more than two elements. The final `simplify_rtx_cc_tests` calls scalar tests, vector tests, and `CONST_POLY_INT` tests.

## State And Invariants

The main state is immutable RTL expression structure (`rtx`) plus mode metadata (`machine_mode`, `fixed_size_mode`, `scalar_int_mode`, vector element modes, sizes, precisions, and poly-int offsets). The simplifiers return existing operands, newly generated RTL nodes, constants such as `CONST0_RTX`/`CONSTM1_RTX`, or `NULL_RTX` to signal no valid simplification.

`simplify_subreg` preserves several invariants:

- `op` must either have `innermode` or `VOIDmode`.
- `byte` must align to `outersize` and must not start beyond `innersize`.
- Nested subreg folding must preserve memory layout, including endian-sensitive `subreg_memory_offset`.
- Paradoxical subregs use byte offset zero after validating that the computed final offset matches the required paradoxical layout.
- Generated fallback subregs must pass `validate_subreg`.
- Promotion metadata is copied only for lowpart integer cases where the new mode size remains within the promoted range.
- Memory subregs are not formed if they would depend on mode-dependent addressing, unsafe volatile access, insufficient strict alignment, or widening.

The selftest state uses monotonically increasing pseudo-register numbers from `make_test_reg`. Test vectors are built with `rtx_vector_builder`, `gen_const_vec_duplicate`, and `gen_const_vec_series`; assertions compare either structural equality (`ASSERT_RTX_EQ`) or pointer identity where expected.

## Dependencies

This chunk depends heavily on GCC RTL and machine-mode infrastructure:

- RTL access and predicates: `GET_CODE`, `GET_MODE`, `XEXP`, `SUBREG_REG`, `SUBREG_BYTE`, `REG_P`, `MEM_P`, `CONSTANT_P`, `COMPARISON_P`, `CONST_VECTOR_ELT`, `CONST_VECTOR_NELTS_PER_PATTERN`, `CONST_VECTOR_STEPPED_P`, `CONST_POLY_INT_P`.
- RTL constructors and simplifier APIs: `gen_rtx_SUBREG`, `gen_rtx_REG_offset`, `gen_rtx_PARALLEL`, `gen_rtvec`, `gen_rtx_VEC_SELECT`, `gen_vec_duplicate`, `simplify_gen_unary`, `simplify_gen_binary`, `simplify_gen_relational`, `simplify_unary_operation`, `simplify_binary_operation`, `simplify_ternary_operation`, `simplify_relational_operation`, `simplify_const_relational_operation`.
- Mode and layout helpers: `GET_MODE_SIZE`, `GET_MODE_BITSIZE`, `GET_MODE_PRECISION`, `GET_MODE_UNIT_SIZE`, `GET_MODE_NUNITS`, `GET_MODE_INNER`, `GET_MODE_CLASS`, `FLOAT_MODE_P`, `VECTOR_MODE_P`, `SCALAR_INT_MODE_P`, `int_mode_for_size`, `mode_for_vector`, `subreg_lowpart_offset`, `subreg_highpart_offset`, `subreg_lsb_1`, `subreg_memory_offset`, `byte_lowpart_offset`, `paradoxical_subreg_p`, `validate_subreg`.
- Poly-int and integer helpers: `known_eq`, `known_ne`, `known_le`, `known_ge`, `known_lt`, `known_gt`, `maybe_ge`, `maybe_gt`, `maybe_lt`, `ordered_p`, `multiple_p`, `constant_multiple_p`, `constant_lower_bound`, `poly_wide_int::from`, `const_poly_int_value`, `immed_wide_int_const`, `wi::neg_p`, `wi::lrshift`.
- Target and memory hooks: `native_encode_rtx`, `native_decode_rtx`, `native_decode_vector_rtx`, `mode_dependent_address_p`, `MEM_ADDR_SPACE`, `MEM_VOLATILE_P`, `have_insn_for`, `STRICT_ALIGNMENT`, `MEM_ALIGN`, `GET_MODE_ALIGNMENT`, `adjust_address_nv`, `simplify_subreg_regno`, `HARD_REGISTER_P`, `HARD_REGISTER_NUM_P`, `ORIGINAL_REGNO`.
- Selftest dependencies: `ASSERT_RTX_EQ`, `ASSERT_RTX_PTR_EQ`, `ASSERT_EQ`, `ASSERT_TRUE`, `ASSERT_FALSE`, `NUM_MACHINE_MODES`, `NUM_POLY_INT_COEFFS`, and fixed modes/constants such as `QImode`, `HImode`, `SImode`, `DImode`, `BImode`, `word_mode`, `const0_rtx`, `const1_rtx`, `constm1_rtx`.

## Risks And Edge Cases

The chunk has many endian- and layout-sensitive transformations. Immediate subreg encoding must account for big-endian leading bytes and little-endian trailing bytes in paradoxical cases. Nested subreg folding uses memory offsets rather than simply adding byte offsets, so replacing it with simpler arithmetic would be risky.

Variable-length vectors and polynomial offsets are deliberately conservative. Several folds require constant bytes, ordered sizes, constant vector lengths, or known divisibility. Returning `NULL_RTX` in unknown cases is part of the correctness contract; forcing a simplification when `known_*` or `maybe_*` predicates cannot prove it would risk invalid RTL for scalable-vector targets.

Floating subreg simplification is intentionally guarded by byte round-tripping. Without the second encode comparison, byte sequences that decode to a representable but non-identical floating RTX could be silently canonicalized.

The hard-register path depends on target register layout and `simplify_subreg_regno`. It only propagates `ORIGINAL_REGNO` for lowpart subregs because partial-register alias information cannot encode the internal offset.

The memory path can split volatile memory only when there is no whole-mode move instruction for `innermode`. This is a target-sensitive compromise; changing the condition could alter volatile access count or instruction selection.

The logic-distribution folds rely on mode precision and word-count checks to avoid turning word-mode operations into narrower operations or creating more expensive multiword logic. They also recursively call `simplify_subreg`, so termination depends on the recursive calls making structural progress into operands.

Vector boolean modes are special because their element indexing can be bit-based rather than byte-based. The selftests explicitly skip one `VEC_MERGE` scalar subreg case for vector booleans, and the constant-vector subreg helper operates in bits for such modes in its earlier, cross-chunk setup.

The selftests are compiled only under `CHECKING_P`; they validate many assumptions but do not run in normal compiler builds. They also choose representative extension/truncation mode combinations rather than exhaustively testing every legal pair.

## Unresolved Cross-Chunk References

The chunk starts after the signature and first half of `simplify_const_vector_subreg`. Earlier lines define `out_npatterns`, `out_elt_bits`, `x_sequence_bits`, and the vector-bool bit-level setup that the visible tail consumes.

`simplify_const_vector_byte_offset` is called at line 8474 but defined immediately before this chunk. Its behavior affects which byte offset `CONST_VECTOR` subregs see before any visible simplification runs.

Many core simplifiers called here are defined earlier in this file or elsewhere: `simplify_truncation`, `simplify_merge_mask`, unary/binary/ternary/relational simplifiers, constant relation simplifiers, and vector series/duplicate simplifications. The selftests in this chunk verify those external implementations but do not define them.

Target hooks and machine-description-sensitive predicates such as `have_insn_for`, `simplify_subreg_regno`, hard-register numbering, memory address dependence, mode sizes, and endian macros are external to this chunk and can change which folds are legal on a given target.

The public callers of `simplify_rtx_cc_tests` and the build-time wiring for `CHECKING_P` selftests are outside this range. The chunk defines the test entry point but not where the GCC selftest framework invokes it.

