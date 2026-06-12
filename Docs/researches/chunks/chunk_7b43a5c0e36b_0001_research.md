# Chunk Research: chunk_7b43a5c0e36b_0001

Source path: `sources/gcc/gcc/optabs.cc`
Line range: 1-8437

## Scope and Role

This chunk covers almost all of GCC's `optabs.cc`, the RTL expansion layer that turns tree/RTL operations into target machine patterns, synthesized instruction sequences, or libgcc/libcall fallbacks. The file is the central dispatcher for arithmetic optabs, unary optabs, comparisons and conditional branches, conditional moves, scalar/vector conversions, vector permutations and comparisons, highpart multiplication, and atomic operations.

The visible range begins at the file prologue and includes all major expansion entry points through `create_integer_operand`, `insn_operand_matches`, and `valid_multiword_target_p`. It stops inside the generic `maybe_legitimize_operand` helper used by the later `maybe_gen_insn`, `maybe_expand_insn`, and related wrappers, so the final operand-legitimization control flow is only partially visible.

## Visible APIs and Entry Points

- Arithmetic expansion APIs include `expand_widen_pattern_expr`, `expand_ternary_op`, `simplify_expand_binop`, `force_expand_binop`, `expand_binop`, `sign_expand_binop`, `expand_simple_binop`, `expand_twoval_unop`, `expand_twoval_binop`, and `expand_twoval_binop_libfunc`.
- Unary expansion APIs include `expand_unop`, `expand_simple_unop`, `maybe_emit_unop_insn`, `emit_unop_insn`, `expand_abs_nojump`, `expand_abs`, `expand_one_cmpl_abs_nojump`, and `expand_copysign`.
- Comparison and branch APIs include `can_compare_p`, `can_vec_cmp_compare_p`, `can_vec_set_var_idx_p`, `can_vec_extract_var_idx_p`, `prepare_operand`, `emit_cmp_and_jump_insns`, `prepare_float_lib_cmp`, `emit_indirect_jump`, `emit_conditional_move`, `emit_conditional_neg_or_complement`, `emit_conditional_add`, and `gen_cond_trap`.
- Small insn generation helpers include `gen_add2_insn`, `gen_add3_insn`, `have_add2_insn`, `gen_addptr3_insn`, `have_addptr3_insn`, `gen_sub2_insn`, `gen_sub3_insn`, `have_sub2_insn`, and `gen_extend_insn`.
- Conversion APIs include `expand_float`, `expand_fix`, `expand_fixed_convert`, `expand_sfix_optab`, and the libcall argument helper `prepare_libcall_arg`.
- Vector APIs include `get_rtx_code_1`, `get_rtx_code`, `vector_compare_rtx`, `expand_vec_perm_const`, `expand_vec_perm_var`, `expand_vec_series_expr`, `expand_vec_cmp_expr`, `vec_perm_and_mask`, and `expand_mult_highpart`.
- Atomic APIs include `expand_sync_lock_test_and_set`, `expand_atomic_test_and_set`, `expand_atomic_exchange`, `expand_atomic_compare_and_swap`, `expand_mem_thread_fence`, `expand_mem_signal_fence`, `expand_atomic_load`, `expand_atomic_store`, and `expand_atomic_fetch_op`.
- Generic operand helpers visible near the boundary include `insn_operand_matches`, `valid_multiword_target_p`, `create_integer_operand`, `maybe_legitimize_operand_same_code`, and the opening of `maybe_legitimize_operand`.
- Debug and query helpers include `have_insn_for` and `debug_optab_libfuncs`.

## Core State and Data

- The chunk is mostly procedural and relies on GCC global compiler state rather than file-local mutable state. Important ambient state includes `cfun`, `optimize`, `flag_trapv`, `flag_finite_math_only`, `reload_completed`, `word_mode`, target endianness macros, and current RTL instruction stream state from `get_last_insn`, `start_sequence`, `end_sequence`, `emit_insn`, and deletion helpers.
- Target capabilities are represented by optab tables and `insn_data`: `optab_handler`, `direct_optab_handler`, `convert_optab_handler`, `find_widening_optab_handler`, `optab_libfunc`, and `convert_optab_libfunc` decide whether expansion uses direct patterns, widening patterns, synthesized sequences, or libcalls.
- Expansion uses `expand_operand` arrays as the uniform bridge to target patterns. Helpers such as `create_output_operand`, `create_input_operand`, `create_fixed_operand`, `create_convert_operand_from`, `create_convert_operand_to`, and `create_integer_operand` encode the desired operand role before later legalization.
- The file is sensitive to RTL modes: `machine_mode`, `scalar_int_mode`, `scalar_float_mode`, vector modes, `word_mode`, `VOIDmode`, `BLKmode`, `CCmode`, and complex modes all drive expansion choices and safety assertions.
- Libcall emission is stateful. `emit_libcall_block_1` rewrites a captured instruction sequence, marks exception behavior, moves safe pseudo-setting insns out of the libcall block, emits the actual block, and attaches `REG_EQUAL` notes when valid.
- Atomic operation selection is encoded through `atomic_op_functions`, which maps an `rtx_code` to modern `__atomic` optabs, legacy `__sync` optabs, no-result forms, and reverse arithmetic codes.

## Control Flow

- Direct binary expansion starts in `expand_binop`: canonicalize subtract-by-constant into add, normalize invalid constant shift counts, try direct target pattern expansion through `expand_binop_directly`, then progressively try reverse rotates, widening multiplies, vector scalar-shift broadcasts, wider modes, multiword synthesis, libcalls, and final widening/libcall-widening fallback.
- `expand_binop_directly` handles operand-mode conversion, expensive constant forcing, commutative operand swapping, vector pack result-mode quirks, pattern generation through `maybe_gen_insn`, `REG_EQUAL` note insertion for multi-insn patterns, and retry without a conflicting target when notes would be invalid.
- Multiword binary synthesis covers bitwise operations by word pieces, doubleword shifts by subword/superword paths with conditional move or branches, doubleword rotates by word shifts and adds, add/sub by carry propagation, doubleword multiplication through word and widening products, and constant doubleword division/modulo optimizations.
- `expand_doubleword_shift` decides whether the effective shift is below or above `BITS_PER_WORD`, tries constant folding, tries conditional moves when available, and otherwise emits branchy control flow. The helper must preserve input halves until their corresponding target halves are no longer needed.
- `expand_doubleword_mod` and `expand_doubleword_divmod` use number-theoretic reductions for constant divisors, but explicitly reject sequences that require libcalls by scanning newly emitted insns for `CALL_P`.
- Unary expansion starts with direct target patterns via `expand_unop_direct`, then special cases leading-bit counts, clrsb, popcount, parity, bswap, bitreverse, floating neg/abs via sign-bit masks, wider-mode open coding, word-at-a-time complement, complement-as-xor, ffs/ctz via clz, libcalls, and wider-mode libcall fallbacks.
- Bit-operation fallbacks are layered: `widen_leading` adjusts wider `clz`/`clrsb` results, `expand_clrsb_using_clz` synthesizes clrsb from shifts/xor/clz, `expand_ctz` uses `clz(x & -x)`, `expand_ffs` wraps `ctz`/`clz` with zero handling, and doubleword variants split the value into word halves and conditionally add a word-size offset.
- Floating absolute, negation, and copysign use direct optabs first, then sign-bit manipulation or abs/neg plus branch paths depending on real format sign-bit metadata and available target patterns.
- Comparison expansion flows through `prepare_cmp_insn`, which canonicalizes constants, handles `BLKmode` through `cmpmem`/`cmpstr` or library block compare, avoids trapping operands across non-call-exception regions, prepares direct compare operands in the same or wider modes, and falls back to integer or floating comparison libcalls.
- `emit_cmp_and_jump_insns` canonicalizes compare operands and conditions, supports test-and-branch optabs for known single-bit truth values, recognizes vector boolean comparisons feeding scalar branch tests, emits masked and length-aware vector branch forms, degrades among vector branch optabs and generic cbranch optabs, then emits the final conditional jump with optional branch probability.
- Conditional move expansion builds or accepts a comparison RTL, prepares comparison operands, tries `movcc_optab`, and retries with reversed true/false operands when the preferred ordering does not match target predicates. Conditional negate/complement and conditional add are analogous but use `negcc_optab`, `notcc_optab`, and `addcc_optab`.
- Conversion expansion for `expand_float` and `expand_fix` searches wider input/output mode pairs, handles unsigned conversion by signed conversion plus correction when needed, has special bfloat-to-single paths that temporarily alter `flag_finite_math_only`, and uses libcalls when no inline expansion is possible.
- Vector permutation expansion first tries zero-fill permutes as vector shifts, then target hook `targetm.vectorize.vec_perm_const`, then byte-mode constant permutes, and finally general `vec_perm_optab` using a selector mode that must fit the indices. Variable permutes try direct element permute first, then lower selectors to byte offsets when a byte permute is available.
- Atomic expansion prefers modern `__atomic` patterns, falls back to legacy `__sync` patterns, selected libcalls, or compare-and-swap loops. Load/store paths enforce consistency with `can_atomic_load_p`, emit memory barriers according to memory model, and avoid emulating wide loads by CAS because that would write to memory.

## Dependencies

- The chunk depends on GCC RTL, tree, optab, expression expansion, target hook, and libfunc infrastructure from headers such as `rtl.h`, `tree.h`, `target.h`, `optabs.h`, `expmed.h`, `emit-rtl.h`, `recog.h`, `expr.h`, `optabs-tree.h`, `libfuncs.h`, `internal-fn.h`, `gimple.h`, and SSA/liveness headers.
- Target-specific behavior is central: `targetm.shift_truncation_mask`, `targetm.gen_jump`, `targetm.have_indirect_jump`, `targetm.vectorize.vec_perm_const`, `targetm.libgcc_shift_count_mode`, `targetm.libgcc_cmp_return_mode`, `targetm.have_memory_blockage`, `targetm.have_mem_thread_fence`, `targetm.have_memory_barrier`, and atomic test-and-set hooks all steer expansion.
- Machine descriptions supply the concrete `insn_code` implementations, operand modes, predicates, and `GEN_FCN` constructors used throughout. Most helpers assume optab and predicate tables are initialized consistently.
- Expression and RTL helpers from other compiler subsystems are required: `expand_expr`, `expand_normal`, `expand_shift`, `expand_divmod`, `expand_addsub_overflow`, `convert_to_mode`, `convert_modes`, `convert_move`, `force_reg`, `copy_to_reg`, `copy_to_mode_reg`, `operand_subword_force`, `gen_lowpart`, `force_lowpart_subreg`, and `emit_store_flag_force`.
- Libcall paths depend on libgcc/libfunc registration, calling convention helpers, `emit_library_call_value`, `emit_library_call`, `hard_libcall_value`, and exception-region annotation.
- Vector paths depend on `vec_perm_builder`, `vec_perm_indices`, selector-fitting helpers, `rtx_vector_builder`, related integer vector modes, and vector boolean tree/type metadata.
- Atomic paths depend on memory model predicates such as `is_mm_relaxed`, `is_mm_seq_cst`, `is_mm_release`, `is_mm_acq_rel`, `is_mm_sync`, plus `can_atomic_load_p` and `can_compare_and_swap_p`.

## Risks and Invariants

- Backtracking is pervasive. Many paths emit speculative RTL, then call `delete_insns_since` or discard a sequence on failure. Any missing rollback can leave invalid partial code in the instruction stream.
- `REG_EQUAL` notes are carefully guarded by `add_equal_note`. Notes are skipped or expansion is retried when the target overlaps operands; incorrect notes can mislead CSE and later RTL optimizers.
- Mode correctness is a hard invariant. Many routines assume operands have compatible modes or explicitly convert constants and `VOIDmode` operands. Bugs here tend to become predicate failures, invalid subregs, or wrong sign/zero extension.
- Multiword synthesis relies on `valid_multiword_target_p`, endianness, word ordering, and non-overlap between target and source pieces. Reusing a memory or overlapping target too aggressively can clobber source halves before use.
- Shift synthesis must honor target truncation behavior. `expand_doubleword_shift` distinguishes undefined large word shifts from masked shifts and has special handling for `SHIFT_COUNT_TRUNCATED`-like masks.
- Libcall blocks interact with exception semantics. `emit_libcall_block_1` may mark calls nothrow/nonlocal-safe or preserve EH notes for trapping operations; changing equivalence expressions or trap flags can affect exception handling.
- Comparison expansion has several non-obvious vector fast paths based on SSA definitions and gimple patterns. These paths depend on the producer comparison still being recognizable and on mask/length operands appearing in expected positions.
- Floating conversion fallback has rounding and signed-zero constraints. Unsigned float/fix correction paths deliberately avoid double rounding and use branches around boundary cases.
- Atomic fallbacks are constrained by memory-model semantics and atomicity consistency. The code refuses to synthesize non-sync wide operations when matching atomic loads are unavailable, and barriers differ between `__atomic` and legacy `__sync` patterns.
- The generic operand legalization code near the chunk boundary handles memory address side effects conservatively. It only forces non-side-effecting addresses into registers; auto-modifying addresses must not be copied blindly.

## Unresolved Cross-Chunk References

- The line range ends inside `maybe_legitimize_operand`, immediately after the `EXPAND_CONVERT_TO` case begins. The remaining switch cases, return behavior, and interaction with `maybe_legitimize_operands`, `maybe_gen_insn`, `maybe_expand_insn`, `expand_insn`, and `expand_jump_insn` continue after line 8437.
- Earlier code calls `maybe_legitimize_operands`, `maybe_gen_insn`, `maybe_expand_insn`, `expand_insn`, and `expand_jump_insn`; their complete implementations are outside this chunk even though their opening support helpers are visible.
- Several target capability functions and optab helpers are external to this file, including `can_extend_p`, `can_float_p`, `can_fix_p`, `can_mult_highpart_p`, `get_vec_cmp_icode`, `get_vec_cmp_eq_icode`, `qimode_for_vec_perm`, and `selector_fits_mode_p`.
- Multiword division/modulo paths call `expand_divmod` and overflow helpers implemented elsewhere; this chunk only shows the optab-level optimization wrapper.
- The report cannot confirm all operand legalization behavior after line 8437, especially handling of `EXPAND_CONVERT_FROM`, `EXPAND_ADDRESS`, `EXPAND_INTEGER`, output reuse, and operand-copying constraints.
