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
