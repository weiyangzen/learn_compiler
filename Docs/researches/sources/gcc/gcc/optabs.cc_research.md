# Research: sources/gcc/gcc/optabs.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7b43a5c0e36b_0001: lines 1-8437
- chunk_97b44829e6f9_0002: lines 8438-8692

## Synthesized Findings

### chunk_7b43a5c0e36b_0001 lines 1-8437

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


### chunk_97b44829e6f9_0002 lines 8438-8692

# Chunk Research: chunk_97b44829e6f9_0002

Source path: `sources/gcc/gcc/optabs.cc`  
Line range: 8438-8692

## Scope Notes

This chunk starts inside the private operand-legitimization routine `maybe_legitimize_operand`, beginning at the tail of the `EXPAND_CONVERT_TO` case and covering `EXPAND_CONVERT_FROM`, address, integer, and undefined-input handling. It then covers the public helper `create_convert_operand_from_type`, the reusable-operand predicate `can_reuse_operands_p`, the operand-array legitimizer `maybe_legitimize_operands`, and the generator/emitter wrappers `maybe_gen_insn`, `maybe_expand_insn`, `maybe_expand_jump_insn`, `expand_insn`, and `expand_jump_insn`.

The range ends exactly after `expand_jump_insn`; later optab utilities are outside this chunk.

## APIs

- `create_convert_operand_from_type(class expand_operand *op, rtx value, tree type)`: initializes `op` as an `EXPAND_CONVERT_FROM` input using `TYPE_MODE(type)` and `TYPE_UNSIGNED(type)`.
- `maybe_legitimize_operands(enum insn_code icode, unsigned int opno, unsigned int nops, class expand_operand *ops)`: attempts to make a contiguous operand slice match `insn_data[icode]`, mutating `ops[i].value` on success and rolling back emitted RTL setup on failure.
- `maybe_gen_insn(enum insn_code icode, unsigned int nops, class expand_operand *ops)`: validates operand count against `insn_data[icode].n_generator_args`, legitimizes operands starting at operand 0, and calls the target generator function `GEN_FCN(icode)` for arities 0 through 11.
- `maybe_expand_insn(enum insn_code icode, unsigned int nops, class expand_operand *ops)`: calls `maybe_gen_insn`; if a pattern is produced, emits it with `emit_insn`.
- `maybe_expand_jump_insn(enum insn_code icode, unsigned int nops, class expand_operand *ops)`: jump-instruction variant that emits with `emit_jump_insn`.
- `expand_insn(enum insn_code icode, unsigned int nops, class expand_operand *ops)`: mandatory version of `maybe_expand_insn`; reaches `gcc_unreachable()` if expansion fails.
- `expand_jump_insn(enum insn_code icode, unsigned int nops, class expand_operand *ops)`: mandatory jump variant of `maybe_expand_jump_insn`.

Private helpers visible here:

- The tail of `maybe_legitimize_operand(...)`: handles conversion-from, address, integer, and undefined-input operand types before a final predicate check.
- `can_reuse_operands_p(...)`: decides whether a previously legitimized operand result can be copied for a later operand with the same original value and compatible requirements.

## Control Flow

The visible portion of `maybe_legitimize_operand` shares the `input:` label from the preceding chunk. `EXPAND_CONVERT_TO` converts the value to the requested operand mode and falls through to input validation at line 8438.

For `EXPAND_CONVERT_FROM`, the routine first derives the source mode from `GET_MODE(op->value)` when possible; otherwise it requires the caller-provided `op->mode` to be non-`VOIDmode`. It reads the target operand mode from `insn_data[icode].operand[opno].mode`. If the target operand is a vector mode and the source is scalar, it converts numerically to the vector element mode first. It then broadcasts the scalar to the vector mode when the instruction operand mode still differs. After these transformations it jumps to common input handling, which validates the mode and either accepts the value with `maybe_legitimize_operand_same_code` or copies it into a mode register.

`EXPAND_ADDRESS` converts `op->value` with `convert_memory_address` to the scalar integer address mode stored in `op->mode`, then uses common input handling. `EXPAND_INTEGER` reads the target operand mode from `insn_data`; if the stored `poly_int64` constant exactly truncates to that mode, it creates a constant RTX with `gen_int_mode` and uses common input handling. Otherwise it falls out of the switch and performs only a final `insn_operand_matches` check against the current `op->value`.

`EXPAND_UNDEFINED_INPUT` uses a `SCRATCH` RTX as the preferred representation of an undefined value. If the target operand predicate rejects the scratch, the code allocates an uninitialized pseudo register with `gen_reg_rtx(op->mode)` and routes through common input handling. If the scratch is accepted, the function returns true immediately.

`can_reuse_operands_p` first rejects operands with different expansion types, caller modes, or target instruction operand modes. It then applies type-specific rules: outputs and undefined inputs are never reusable; fixed, ordinary input, address, and integer operands are reusable; conversion operands are reusable only when the signedness flag also matches.

`maybe_legitimize_operands` records `get_last_insn()` before touching operands and stores each operand's original value in an alloca vector. For each operand, it linearly scans earlier operands. Reuse requires compatible operand requirements, `rtx_equal_p` equality of the original inputs, a nonnull already-legitimized value, and acceptance of that value by the later operand predicate. A reusable value is copied with `copy_rtx`; otherwise the operand is legitimized independently by `maybe_legitimize_operand`. On any failure, the function calls `delete_insns_since(last)` and returns false.

`maybe_gen_insn` asserts that `nops` matches the generated pattern's argument count. After successful operand legitimization, it dispatches through a switch over `nops` and directly calls `GEN_FCN(icode)` with `ops[0].value` through `ops[10].value`. Any arity above 11 reaches `gcc_unreachable()`.

The emitter wrappers are thin: the maybe-variants return false when `maybe_gen_insn` returns null; the mandatory variants convert false into `gcc_unreachable()`.

## State Mutations

- `maybe_legitimize_operand` mutates `op->value` for conversion-from, address conversion, integer materialization, undefined-input pseudo allocation, and any common input-register copy. It may also emit setup RTL indirectly through conversion, broadcast, address, and copy helpers.
- `maybe_legitimize_operands` mutates each `ops[i].value` in place and may reuse an earlier transformed operand value for later tied/equal operands.
- `maybe_legitimize_operands` preserves instruction-stream state on failure by deleting instructions emitted after its saved `last` instruction.
- `maybe_gen_insn` leaves successfully legitimized operand values in `ops`; callers observe output operand allocation and input copies through the same array.
- `maybe_expand_insn` and `maybe_expand_jump_insn` append the generated pattern to the current RTL instruction stream with either normal-insn or jump-insn emission.
- `expand_insn` and `expand_jump_insn` do not add new state beyond their maybe-variants, but they intentionally make failure unrecoverable.

## Dependencies

This chunk depends on `class expand_operand` and `enum expand_operand_type` from `optabs.h`, especially the fields `type`, `unsigned_p`, `target`, `mode`, `value`, and `int_value`.

Target instruction metadata comes from `insn_data[(int) icode]`, including operand modes, predicate matching via `insn_operand_matches`, and `n_generator_args`. Pattern construction depends on generated backend functions reached through `GEN_FCN(icode)`.

RTL and mode helpers used here include `GET_MODE`, `VOIDmode`, `VECTOR_MODE_P`, `GET_MODE_INNER`, `convert_modes`, `convert_to_mode` from the preceding visible case, `expand_vector_broadcast`, `convert_memory_address`, `as_a<scalar_int_mode>`, `known_eq`, `trunc_int_for_mode`, `gen_int_mode`, `gen_reg_rtx`, `copy_to_mode_reg`, `copy_rtx`, `rtx_equal_p`, `get_last_insn`, `delete_insns_since`, `emit_insn`, and `emit_jump_insn`.

The code also depends on GCC assertion/control helpers such as `gcc_assert`, `gcc_unreachable`, and `XALLOCAVEC`.

Known callers visible elsewhere in `optabs.cc` and nearby files use these helpers to expand arithmetic, vector comparisons, vector shifts, compare operands, indirect jumps, switch lowering (`casesi`), and builtin/explow operand preparation. Public declarations for the exported helpers are in `optabs.h`.

## Risks And Edge Cases

- The chunk begins mid-case in `maybe_legitimize_operand`; the exact behavior of common `input:` handling and the start of `EXPAND_CONVERT_TO` are defined immediately before this range.
- `EXPAND_CONVERT_FROM` relies on callers to provide a non-`VOIDmode` mode when `op->value` has no mode. A missing mode triggers an assertion rather than recoverable failure.
- Vector conversion-from handling assumes the only allowed post-conversion mismatch is scalar-to-vector broadcast. Any other mismatch reaches `gcc_assert(VECTOR_MODE_P(imode) && !VECTOR_MODE_P(mode))`.
- `EXPAND_ADDRESS` casts `mode` to `scalar_int_mode`; callers must create address operands with an appropriate integer mode.
- `EXPAND_INTEGER` only materializes the integer when exact truncation to the target mode is known. If not, it falls back to predicate matching of the existing `MAX_MODE_INT` constant created by `create_integer_operand`, which may or may not satisfy the backend predicate.
- Undefined inputs deliberately allow either `SCRATCH` or an uninitialized pseudo. Backend predicates that accept scratch get a different representation than those that require a register.
- Operand reuse intentionally excludes outputs and undefined inputs. Reusing either would tie state that should remain distinct.
- Reuse uses `copy_rtx(ops[j].value)` after checking predicate acceptance for the later operand. This preserves operand equality for tied inputs while avoiding shared mutable RTX structure where copying matters.
- Failure rollback in `maybe_legitimize_operands` deletes emitted instructions since the entry snapshot, but `ops[i].value` mutations are not restored. Callers should treat operand arrays as modified after a failed maybe call.
- `maybe_gen_insn` only supports generated instruction functions with up to 11 operands. Higher arity would assert unreachable even if metadata allowed it.
- The mandatory wrappers are only safe when the caller has already established that the target instruction pattern must be valid for the prepared operands.

## Unresolved Cross-Chunk References

- Lines immediately before 8438 define `maybe_legitimize_operand_same_code`, the start of `maybe_legitimize_operand`, the `input:` label, and the `EXPAND_FIXED`, `EXPAND_OUTPUT`, `EXPAND_INPUT`, and `EXPAND_CONVERT_TO` setup paths.
- `create_integer_operand` is defined just before this chunk and determines the fallback `op->value` used when `EXPAND_INTEGER` cannot exactly truncate to the target mode.
- `optabs.h` defines the construction helpers that callers use to populate `expand_operand` arrays before this chunk processes them.
- Backend-generated `insn_data`, operand predicates, and `GEN_FCN` implementations are outside this source file; their modes, predicate behavior, and arities determine whether this generic expansion layer succeeds.
- Callers outside this chunk decide whether failed maybe-expansion is recoverable, whether mutated operands may be reused after failure, and whether mandatory `expand_*` wrappers are appropriate.

