# Chunk Research: chunk_ad06d219381c_0003

Source path: `sources/gcc/gcc/config/i386/i386-expand.cc`
Line range: 18008-27924

## Scope

This chunk covers a large middle-to-late section of the i386 RTL expansion implementation. It starts inside the tail of `ix86_expand_vector_init_one_nonzero`, then defines vector initialization, vector element set/extract, vector reductions, i387/SSE scalar math expansion helpers, the main x86 constant vector permutation recognizer/expander, byte/word vector operation widening helpers, widening multiply helpers, CET `notrack` classification, SSE2 integer absolute value, `pextr`/`pinsr` expansion, reduction splitting, divmod library-call expansion, compare-exchange loop expansion, APX conditional compare generation, broadcast-memory recognition, and ternary-logic recognition/expansion. The range ends inside `ix86_expand_ternlog`, so the final ternlog emission path is incomplete in this chunk.

## APIs And Entry Points

Visible externally callable helpers include:

- `ix86_expand_vector_init`, `ix86_expand_vector_set_var`, `ix86_expand_vector_set`, and `ix86_expand_vector_extract` for constructing vectors and mutating or reading elements.
- `ix86_expand_reduc` and `ix86_split_reduction` for horizontal reductions and reduction-mode splitting.
- `ix86_emit_fp_unordered_jump` and the `ix86_emit_i387_*` family for XFmode transcendental and rounding-related sequences.
- `ix86_expand_lround`, `ix86_expand_lfloorceil`, `ix86_expand_rint`, `ix86_expand_floorceil`, `ix86_expand_floorceildf_32`, `ix86_expand_trunc`, `ix86_expand_truncdf_32`, `ix86_expand_round`, `ix86_expand_rounddf_32`, and `ix86_expand_round_sse4` for scalar SSE/i387 rounding operations.
- `ix86_vectorize_vec_perm_const`, `ix86_expand_vec_extract_even_odd`, and the local `ix86_expand_vec_interleave` wrapper for target vectorizer shuffle expansion.
- `ix86_expand_vecop_qihi_partial`, `ix86_expand_vecop_qihi`, `ix86_expand_mul_widen_evenodd`, `ix86_expand_mul_widen_hilo`, `ix86_expand_sse2_mulv4si3`, and `ix86_expand_sse2_mulvxdi3` for vector arithmetic expansion where native operations are missing or need lane reshaping.
- `ix86_notrack_prefixed_insn_p`, `ix86_expand_sse2_abs`, `ix86_expand_pextr`, `ix86_expand_pinsr`, `ix86_expand_divmod_libfunc`, `ix86_expand_atomic_fetch_op_loop`, `ix86_expand_cmpxchg_loop`, `ix86_expand_fast_convert_bf_to_sf`, `ix86_gen_ccmp_first`, `ix86_gen_ccmp_next`, `ix86_ternlog_idx`, `ix86_ternlog_leaf_p`, `ix86_ternlog_operand_p`, and the beginning of `ix86_expand_ternlog`.

Most helper APIs consume or produce GCC RTL (`rtx`, `rtx_insn`, `rtx_code_label`), `machine_mode`, and target feature predicates such as `TARGET_SSE4_1`, `TARGET_AVX2`, `TARGET_AVX512F`, `TARGET_AVX512BW`, `TARGET_XOP`, `TARGET_MMX_WITH_SSE`, and `TARGET_APX_CCMP`. They emit instruction patterns through generated `gen_*` functions from the x86 machine descriptions.

## Control Flow

Vector initialization first classifies inputs in `ix86_expand_vector_init`: mismatched element counts are treated as concatenation of sub-vectors; all-zero constants become a direct zero move; all-same values try duplicate/broadcast expansion; all-constant vectors are loaded as `CONST_VECTOR`; one variable element tries constant-pool plus `vec_set`; otherwise `ix86_expand_vector_init_general` builds the vector by recursive concatenation, interleaving, or packing scalar words into integer temporaries. HF/BF and narrow QI/HI modes are often recast through integer modes to reuse existing instructions.

Element set/extract control flow is mode and ISA gated. Small two-element vectors use `VEC_CONCAT` around an extracted peer element; SSE4.1 and AVX512 paths prefer `VEC_MERGE` or masked blend instructions; wider vectors recurse on extracted halves or quarters; unsupported cases spill the vector to a stack temporary, update or read a scalar slot, and reload.

Reduction expansion repeatedly calls `emit_reduc_half` to move the upper half of the current vector into the lower half, then applies the caller-provided binary reduction pattern until one element-width remains. `emit_reduc_half` selects shuffles, shifts, `vperm2*`, or AVX512 lane shuffles depending on vector width and mode.

The scalar math helpers expand high-level libm-like operations into explicit RTL sequences. The i387 hyperbolic/inverse/log helpers create temporaries, emit x87 elementary operations, use labels and conditional jumps for sign handling, and preserve target results with `emit_move_insn`. The SSE rounding helpers generally compute absolute values, compare against `2**mantissa_bits`, perform arithmetic compensation, restore signs through `ix86_sse_copysign_to_positive`, and use labels to leave large inputs unchanged.

The vector permutation subsystem is a cost-ordered dispatcher. `ix86_vectorize_vec_perm_const` validates mode support, converts HF/BF modes to same-width HI modes, canonicalizes one-operand vs two-operand selectors, optionally does testing-only feasibility with dummy registers, then calls `ix86_expand_vec_perm_const_1`. That dispatcher tries single-instruction patterns first, then two-instruction, three-instruction, four-instruction, and longer fallback sequences. It uses `expand_vselect` and `expand_vselect_vconcat` as generic recognizer probes backed by a cached synthetic `vselect_insn`, and many specialized recognizers for blends, `insertps`, `movss/movsd`, `vpermil`, `pshufb`, `palignr`, interleave, `vperm2f128`, `pblendv`, even/odd extraction, byte shifts, pack/truncate sequences, and AVX512 `vpermt2`/`vpermi2`-style paths.

The QI-to-HI vector operation helpers implement byte multiplication and shifts by widening to word vectors, performing the operation, then narrowing or permuting even elements back. They prefer direct constant-shift tricks, AVX512BW truncation when available and profitable, and otherwise split low/high halves and reassemble via the same permutation engine.

The atomic helpers expand fetch-op and compare-exchange into an explicit load/compare/cmpxchg loop. `ix86_expand_cmpxchg_loop` first loads memory, skips `cmpxchg` if the loaded value differs from expected, emits single- or doubleword compare-and-swap, sets a QImode success flag from flags, and either exits or pauses and branches back to the loop label.

The APX conditional-compare helpers build preparatory operand-expansion sequences separately from generation sequences. `ix86_gen_ccmp_first` handles the first scalar compare and rejects unsupported modes or ordered/unordered FP compares; `ix86_gen_ccmp_next` appends integer ccmp instructions conditioned on the prior comparison and boolean connective.

Ternlog recognition recursively maps registers, memory, constants, `NOT`, `AND`, `IOR`, `XOR`, and existing `UNSPEC_VTERNLOG` nodes to an 8-bit truth-table index. The visible part of `ix86_expand_ternlog` first simplifies degenerate truth tables into constants, moves, `AND`, `IOR`, `XOR`, or `ANDNOT` when side effects allow, then begins canonicalizing operands and constant-vector broadcasts for the full ternlog emission path that continues after this chunk.

## State

The chunk uses local `struct expand_vec_perm_d` instances as the primary shuffle state: `target`, `op0`, `op1`, `vmode`, `nelt`, `perm[]`, `one_operand_p`, and `testing_p`. Helpers mutate this state aggressively, including operand swapping, selector normalization, mode recasting to wider integer vectors, and temporary target replacement.

The only visible persistent static state is `static GTY(()) rtx_insn *vselect_insn`, a cached dummy instruction initialized by `init_vselect_insn` and reused for `recog_memoized` probing of `VEC_SELECT` and `VEC_SELECT` over `VEC_CONCAT`.

Most other state is emitted RTL state: fresh pseudo registers from `gen_reg_rtx`, labels from `gen_label_rtx`, stack temporaries from `assign_stack_temp`, constant-pool memory from `force_const_mem`, and active instruction streams managed by `start_sequence`, `end_sequence`, `push_to_sequence`, `emit_insn`, `emit_jump_insn`, and `emit_label`.

Target feature flags and tuning flags drive most decisions. Examples include `TARGET_INTER_UNIT_MOVES_TO_VEC`, `TARGET_SSE_REDUCTION_PREFER_PSHUF`, `TARGET_PREFER_AVX128`, `TARGET_PREFER_AVX256`, `TARGET_USE_SAHF`, `flag_rounding_math`, `flag_cf_protection`, `flag_cet_switch`, `HONOR_NANS`, and `HONOR_SIGNED_ZEROS`.

## Dependencies

The code depends on GCC RTL construction and simplification APIs, including `gen_rtx_*`, `emit_*`, `expand_simple_binop`, `expand_binop`, `expand_unop`, `expand_fix`, `expand_float`, `force_reg`, `copy_to_reg`, `lowpart_subreg`, `gen_lowpart`, `simplify_gen_subreg`, `validize_mem`, and condition/label helpers.

It depends on generated x86 machine-description expanders such as `gen_vec_interleave_*`, `gen_vec_extract_*`, `gen_vec_set_*`, `gen_sse*_pshuf*`, `gen_avx*_perm*`, `gen_avx512*_blend*`, `gen_atomic_compare_and_swap*`, `gen_setcc_*`, and many vector arithmetic patterns. The report cannot validate those patterns because their definitions are outside this chunk.

The vector permutation logic depends on `MAX_VECT_LEN`, `vec_perm_indices`, `GET_MODE_*` queries, vector mode relations, `recog_memoized`, and the shape of `struct expand_vec_perm_d`, whose definition is outside this line range.

Scalar math and rounding helpers depend on GCC real arithmetic utilities (`REAL_MODE_FORMAT`, `real_2expN`, `real_arithmetic`, `const_double_from_real_value`) and on target flags determining FP exception, NaN, and signed-zero behavior.

The ternlog logic depends on operand predicates such as `bcst_mem_operand`, `bcst_vector_operand`, `memory_operand`, `register_operand`, `vector_all_ones_operand`, `side_effects_p`, and on AVX512 broadcast legality via `VALID_BCST_MODE_P`.

## Risks And Edge Cases

The line range starts and ends mid-function. The preceding part of `ix86_expand_vector_init_one_nonzero` and the trailing part of `ix86_expand_ternlog` are required to understand those two functions completely.

Permutation expansion is sensitive to selector normalization. Many helpers mutate `d->perm`, `d->op0`, `d->op1`, `d->target`, and `d->vmode`; incorrect reuse after a failed recognizer could produce wrong-code. The dispatcher mitigates this by copying `expand_vec_perm_d` for speculative paths and by wrapping probes in temporary instruction sequences, but this remains a high-risk area.

Several paths rely on lane-local restrictions. `pshufb`, `palignr`, AVX2 256-bit lane behavior, and AVX512 BW/VL availability are explicitly checked. A missing lane check would silently choose an instruction that cannot implement the requested cross-lane permutation.

Many optimizations distinguish testing mode from emitting mode. Testing mode sometimes returns true based on ISA-wide coverage assumptions without building the exact sequence, so those assumptions must remain aligned with the later emitting paths.

Byte and halfword operation expansion uses widening, truncation, subregs, and even-element extraction. Risks include signed vs unsigned unpack mismatches, arithmetic right shift sign handling, shift counts at or above element width, and mode-specific AVX512VL/BW availability.

Floating rounding helpers are sensitive to NaNs, infinities, signed zero, and `flag_rounding_math`. Several branches intentionally preserve original operands for large magnitudes and restore signs after arithmetic transformations.

Atomic compare-exchange expansion manually reasons about flags and loop structure. The relaxed path that skips `cmpxchg` when memory differs from expected must preserve both the returned old value and the success boolean, including doubleword low/high comparisons.

Ternlog expansion must avoid duplicating side effects and volatile memory references. The visible code tests `side_effects_p`, `MEM_VOLATILE_P`, and `volatile_ok`, and it intentionally prefers simpler binary instructions for simple expressions. The cut-off prevents confirming the final emitted ternlog instruction selection in this chunk.

## Unresolved Cross-Chunk References

Lines before 18008 contain the beginning of `ix86_expand_vector_init_one_nonzero`, plus likely definitions for vector duplicate helpers, SSE unpack helpers, comparison helpers, and `struct expand_vec_perm_d`.

The generated `gen_*` instruction patterns and predicates referenced throughout this chunk live in x86 machine-description files and generated headers outside this source slice.

The complete implementation of `ix86_expand_ternlog` continues after line 27924. The visible range reaches operand canonicalization and constant-vector broadcast handling but not the final handling for non-broadcast operands or the actual ternlog instruction emission.

Several functions call helpers not defined in this chunk, including `ix86_expand_vector_init_duplicate`, `ix86_expand_int_vcond`, `ix86_expand_sse_movcc`, `ix86_expand_vector_logical_operator`, `ix86_expand_vec_perm_vpermt2`, `ix86_expand_sse_cmp`, `ix86_build_signbit_mask`, `ix86_build_const_vector`, `ix86_expand_sse_unpack`, `ix86_expand_compare`, `ix86_expand_setcc`, `ix86_fp_compare_code_to_integer`, `code_for_ccmp`, and `ix86_broadcast_from_constant`. Their contracts must be resolved in other chunks before producing a full per-file report.
