# Research: sources/gcc/gcc/emit-rtl.h

## Purpose
`emit-rtl.h` is the public interface for GCC's RTL emission and mutation layer. It exposes the per-function RTL state container, argument-lowering metadata, sequence accessors, and the helper APIs that other GCC components use to build registers, rewrite memory references, preserve alias/debug information, and query emission state.

## Important APIs/data structures
- `incoming_args` summarizes RTL-visible incoming-call state: `pops_args`, `size`, `pretend_args_size`, `arg_offset_rtx`, cumulative calling-convention info, and `internal_arg_pointer`.
- `rtl_data` is the per-function RTL state aggregate. It embeds `expr_status`, `emit_status`, `varasm_status`, incoming-argument state, EH/subsection state, ABI and RTL SSA pointers, stack/frame bookkeeping, return labels, temp-slot tracking, stack-alignment tracking, hard-register sets, and many per-pass flags such as `frame_pointer_needed`, `stack_realign_needed`, `is_leaf`, `uses_const_pool`, and `bb_reorder_complete`.
- Convenience macros like `crtl`, `return_label`, `function_beg_insn`, `frame_offset`, `used_temp_slots`, and `frame_pointer_needed` are the primary access pattern for other RTL code.
- Public memory APIs include `mem_attrs_eq_p`, setters for alias/alignment/address-space/expression/offset/size, spill-slot helpers, address replacement helpers, address-adjustment helpers, `set_mem_attributes`, `set_mem_attributes_minus_bitpos`, `get_mem_align_offset`, and `widen_memory_access`.
- Public register and constant APIs include `gen_blockage`, `gen_rtvec`, `copy_insn`, `copy_delay_slot_insn`, `gen_int_mode`, `set_reg_attrs_from_value`, `set_reg_attrs_for_parm`, `set_reg_attrs_for_decl_rtl`, `adjust_reg_mode`, `gen_int_shift_amount`, `valid_for_const_vector_p`, `gen_const_vec_duplicate`, `gen_vec_duplicate`, `gen_const_vec_series`, and `gen_vec_series`.
- Inline sequence helpers `get_current_sequence`, `get_topmost_sequence`, `get_insns`, `set_first_insn`, `get_last_insn`, `set_last_insn`, and `get_max_uid` provide the low-overhead interface to the active emission chain.
- `address_reload_context` provides an overridable `get_reload_reg` hook and a concrete `emit_autoinc` implementation, giving callers controlled extension points for autoincrement address reloads.

## Control flow
- This header does not implement the algorithms, but it defines the control boundaries. Other GCC components create or mutate RTL by calling the declared helpers while reading/writing function-global state via `crtl`.
- Sequence management is intentionally inline and stateful: callers retrieve the current `sequence_stack`, then append or replace `first` and `last` insns through the provided accessors.
- `rtl_data` fields show the lifecycle of an RTL function: argument lowering, stack-frame layout, temporary-slot allocation, EH setup, scheduling/reorg flags, shrink wrapping, leaf-function analysis, and block partitioning all accumulate in this one container.
- The address-manipulation API is layered by contract: `change_address` and `replace_equiv_address` keep different amounts of provenance, `adjust_address_*` variants trade validation versus permissiveness, and `widen_memory_access` explicitly supports target-driven widening.

## Dependencies
- The header assumes GCC core types such as `rtx`, `rtx_insn`, `rtx_note`, `tree`, `poly_int64`, `addr_space_t`, `alias_set_type`, `memmodel`, `machine_mode`, `HARD_REG_SET`, and `CUMULATIVE_ARGS` are already available from earlier includes.
- It refers to subsystems declared elsewhere, including temp-slot management, predefined function ABI handling, and `rtl_ssa::function_info`.
- Several declarations expose contracts with reload/LRA, vector builders, alias analysis, EH, stack layout, and register allocation even though their implementations live outside this header.

## Integration points
- Almost every RTL-producing or RTL-mutating GCC source file can include this header to interact with `crtl`, current insn sequences, and `MEM`/register metadata helpers.
- Passes that need stack, ABI, or frame-state information read the appropriate `rtl_data` fields rather than rebuilding that knowledge.
- Back ends and machine-generated expanders use this header's declarations to request canonical constants, build vector forms, and preserve address or alias semantics when rewriting RTL.
- Reload/LRA-related code can derive custom address reload behavior by subclassing `address_reload_context`.

## Risks
- `rtl_data` is very broad and stateful. Consumers can accidentally couple themselves to flags whose validity depends on a particular phase, as several comments note explicitly.
- The convenience macros around `crtl` make access cheap but hide ownership and lifetime; misuse can lead to phase-ordering bugs.
- The address-adjustment API family is subtle. Callers must choose between preserving provenance, dropping it, validating addresses, or accepting nonvalidated forms; using the wrong helper can create latent miscompilation bugs.
- Because many fields are target- or pass-specific, the header's apparent simplicity hides complex invariants enforced only in the implementation and by surrounding passes.

## Test/build signals
- There are no tests in the header itself.
- Strong build signals come from the fact that this header sits on a heavily shared interface surface: signature or structure breakage would ripple broadly through GCC RTL code at compile time.
- Runtime confidence depends on downstream tests of expansion, reload, scheduling, alias handling, and debug info, since those subsystems all consume the declared contracts.
