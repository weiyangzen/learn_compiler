# Research: sources/gcc/gcc/rtlanal.cc

## Purpose
`rtlanal.cc` is GCC's central RTL analysis utility implementation. It provides reusable predicates, walkers, cost estimators, register/memory reference extraction, condition canonicalization, bit-knowledge inference, and address decomposition helpers that later RTL optimization and code-generation passes depend on.

## Important APIs/Data Structures
- `generic_subrtx_iterator<T>` methods `add_single_to_queue`, `add_subrtxes_to_queue`, and `free_array` implement non-recursive RTL traversal over `e`/`E` operands, including special handling for `INSN` and `SEQUENCE` forms.
- Global tables `rtx_all_subrtx_bounds` and `rtx_nonconst_subrtx_bounds` cache compact subrtx-layout metadata per `rtx_code`.
- `rtx_properties` methods `try_to_add_reg`, `try_to_add_dest`, `try_to_add_src`, `try_to_add_pattern`, and `try_to_add_insn` populate `rtx_obj_reference` records for register and memory accesses, plus side-effect flags such as `has_call`, `has_asm`, `has_pre_post_modify`, and `has_volatile_refs`.
- Register/use-note helpers such as `set_of`, `single_set_2`, `multiple_sets`, `dead_or_set_p`, `find_reg_note`, `add_reg_note`, `remove_note`, and `remove_reg_equal_equiv_notes` provide the low-level inspection/editing layer for REG_NOTES and SET semantics.
- Side-effect and trapping predicates include `volatile_insn_p`, `volatile_refs_p`, `side_effects_p`, `may_trap_p`, `may_trap_or_fault_p`, `computed_jump_p`, and `keep_with_call_p`.
- Dataflow/value reasoning APIs `nonzero_bits`, `num_sign_bit_copies`, `pattern_cost`, `insn_cost`, `seq_cost`, `canonicalize_condition`, `get_condition`, and `truncated_to_mode` encode machine-independent facts that target hooks may refine.
- Address-analysis APIs `decompose_address`, `decompose_lea_address`, `decompose_mem_address`, `update_address`, `get_index_scale`, and `get_index_code` fill an `address_info` decomposition from RTL address trees.

## Control Flow
- Initialization starts in `init_rtlanal`, which loops over all `rtx_code` values, calls `setup_reg_subrtx_bounds`, and fills the precomputed traversal metadata; `init_num_sign_bit_copies_in_rep` separately seeds mode-representation tables used by truncation analysis.
- Reference extraction begins with `rtx_properties::try_to_add_insn`, which branches on `CALL_P`, injects implicit global-register and memory references for calls, scans `CALL_INSN_FUNCTION_USAGE`, and optionally includes `REG_EQUAL`/`REG_EQUIV` notes. Non-call instructions route directly to `try_to_add_pattern`.
- `try_to_add_pattern` dispatches by pattern kind (`COND_EXEC`, `PARALLEL`, `ASM_OPERANDS`, `CLOBBER`, `SET`, or fallback source walk). `try_to_add_dest` peels wrappers like `ZERO_EXTRACT`, `STRICT_LOW_PART`, and `SUBREG`, while `try_to_add_src` performs a subrtx walk and marks MEM, SUBREG, autoincrement, volatile, asm, and call cases.
- Bit-knowledge inference is layered: public `nonzero_bits` and `num_sign_bit_copies` normalize mode and delegate to `cached_nonzero_bits`/`cached_num_sign_bit_copies`, which avoid exponential recursion on repeated subexpressions before entering the large rule engines `nonzero_bits1` and `num_sign_bit_copies1`.
- Condition recovery in `canonicalize_condition` starts from a branch/set condition, may walk backwards through prior single-set instructions in the same basic block, rewrites compare-against-zero patterns into direct comparisons, swaps constants to operand 2, and canonicalizes inclusive comparisons like `LE`/`GEU` into strict forms when constant arithmetic is safe. `get_condition` is the branch-oriented wrapper around that logic.
- Address decomposition strips mode/extension/alignment wrappers with `strip_address_mutations`, then classifies automodify, increment/decrement, or normal `PLUS`-tree operands into `segment`, `base`, `index`, and `disp` slots. `update_address` simply re-runs the decomposition after mutations.

## Dependencies
- Includes `rtl.h`, `rtlanal.h`, `rtl-iter.h`, `emit-rtl.h`, `recog.h`, `addresses.h`, `regs.h`, `df.h`, `predict.h`, `memmodel.h`, `function-abi.h`, and target/backend headers such as `target.h`, `tm_p.h`, and `insn-config.h`.
- Uses many target hooks through `targetm`, `rtl_hooks`, `load_extend_op`, `memory_address_addr_space_p`, `target_default_pointer_address_modes_p`, and `ok_for_base_p_1`.
- Relies on GCC RTL object model macros and constructors such as `GET_CODE`, `GET_RTX_FORMAT`, `XEXP`, `XVECEXP`, `REG_P`, `MEM_P`, `CALL_P`, `gen_rtx_fmt_ee`, and `gen_int_mode`.
- Integrates with control-flow and pass state through `basic_block`, `BLOCK_FOR_INSN`, `prev_nonnote_nondebug_insn`, and register/global state like `global_reg_set`, `global_regs`, and `reload_completed`.

## Integration Points
- Passes that need exact use/def summaries can construct `vec_rtx_properties` via declarations in `rtlanal.h`, then call the `try_to_add_*` or growing wrappers implemented here.
- Combination, if-conversion, schedulers, CSE, and branch optimizers can reuse `canonicalize_condition`, `get_condition`, `pattern_cost`, `insn_cost`, and `seq_cost` instead of open-coding instruction semantics.
- Target-specific RTL behavior is refined through hooks used here: `rtl_hooks.reg_nonzero_bits`, `rtl_hooks.reg_truncated_to_mode`, `targetm.insn_cost`, `targetm.address_cost`, `targetm.addr_space.address_mode`, `targetm.calls.function_value_regno_p`, and `targetm.mode_rep_extended`.
- Address legality and reload-sensitive transformations can decompose/rebuild memory operands via the `address_info` helpers rather than pattern-matching address trees ad hoc.

## Risks
- `rtlanal.cc` spans many unrelated responsibilities, so behavioral changes can silently affect dozens of RTL passes through shared predicates.
- The bit-analysis engines deliberately guard against exponential recursion; changes that bypass `cached_nonzero_bits` or the macro barrier around `cached_num_sign_bit_copies` risk compile-time blowups.
- Several routines encode target and mode assumptions, such as pointer extension behavior, load-extension semantics, store-flag values, and representation extension stickiness. Incorrect target-hook contracts can produce wrong-code rather than clean failures.
- Backward condition recovery in `canonicalize_condition` is CFG-sensitive and stops at block boundaries, `REG_INC`, or non-single-set cases; consumers that assume it always succeeds need fallbacks.
- Address decomposition treats wrapper operations like `SUBREG`, `AND -X`, and low-bit extracts as address mutations. Targets with unusual addressing semantics are exposed if those normalizations become too aggressive.

## Test/Build Signals
- No file-local tests or assertions entry point exists, but the implementation contains many `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable` checks that fire in checking builds when RTL invariants are violated.
- Bit-analysis comments explicitly mention regression history such as a `nullstone` testcase and PR123501, signaling that these routines are exercised by optimization regression suites.
- The file is part of the normal GCC backend build and pulls in broad backend headers; build breakage here would surface quickly because many compilation units depend on declarations in `rtl.h` that are implemented by this file.
