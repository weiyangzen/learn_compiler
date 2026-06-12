# Chunk Research: chunk_34c0c226f163_0005

Source: `sources/gcc/gcc/config/arm/arm.cc`
Line range: 35071-36121

## Scope

This chunk covers the tail end of the ARM backend file. It includes the decrementing-counter half of MVE DLSTP loop validation, the common DLSTP loop recognizer, doloop prediction and unroll suppression hooks, the VPT-to-DLSTP transform implementation, CHECKING selftests for generated CPU/FPU data, stack protector and Thumb1 asm-adjust helpers, far branch assembly generation, MVE mode helpers, `_BitInt` target information, noce profitability filtering, TPIDR load assembly output, and the final `gt-arm.h` include.

## APIs And Entry Points

- `arm_mve_dlstp_check_dec_counter(loop *, rtx_insn *, rtx, rtx)` validates decrementing-counter MVE tail-predicated low-overhead loop shapes and returns the loop's `vctp_insn` on success.
- `arm_mve_loop_valid_for_dlstp(loop *)` is the common validator for supported DLSTP loop forms. It finds the loop VCTP, classifies the loop counter by IV step, and dispatches to incrementing or decrementing validators.
- `arm_predict_doloop_p(struct loop *)` implements `TARGET_PREDICT_DOLOOP_P`, predicting whether GIMPLE loops should later become ARM low-overhead loops.
- `arm_loop_unroll_adjust(unsigned, struct loop *)` implements `targetm.loop_unroll_adjust`, returning `0` to block unrolling when an MVE DLSTP transform appears possible.
- `arm_emit_mve_unpredicated_insn_to_seq(rtx_insn *)` emits an unpredicated equivalent of a VPT-predicated MVE instruction into the current RTL sequence.
- `arm_mve_propagate_zero_pred_p(vec<rtx_insn *> *, rtx_insn *, rtx)` tracks whether an instruction's vector result has zeroed tail lanes, used to validate implicit predication.
- `arm_attempt_dlstp_transform(rtx label)` is exported through `arm-protos.h` and called from `thumb2.md`; it rewrites a loop body from explicit VPT-predicated MVE instructions to unpredicated instructions suitable for DLSTP/LETP.
- Under `#if CHECKING_P`, `selftest::arm_test_cpu_arch_data`, `selftest::arm_test_fpu_data`, and `selftest::arm_run_selftests` validate generated architecture, CPU, extension, and FPU ISA-bit tables. `TARGET_RUN_TARGET_SELFTESTS` is rebound to `selftest::arm_run_selftests`.
- `arm_stack_protect_guard(void)` implements `TARGET_STACK_PROTECT_GUARD`.
- `thumb1_md_asm_adjust(...)` is a Thumb1-specific `TARGET_MD_ASM_ADJUST` worker selected elsewhere during target initialization.
- `arm_gen_far_branch(rtx *, int, const char *, const char *)` emits a two-step conditional branch sequence for large functions.
- `arm_mode_base_reg_class(machine_mode)` customizes base register class selection for several MVE memory modes.
- `targetm` is defined as `TARGET_INITIALIZER` after the local target hook macro setup.
- `arm_get_mask_mode(machine_mode)` implements `TARGET_VECTORIZE_GET_MASK_MODE`.
- `arm_bitint_type_info(int, bitint_info *)` implements `TARGET_C_BITINT_TYPE_INFO`.
- `arm_noce_conversion_profitable_p(rtx_insn *, noce_if_info *)` implements `TARGET_NOCE_CONVERSION_PROFITABLE_P`.
- `arm_output_load_tpidr(rtx, bool)` emits assembly for reading the selected TPIDR register.
- `arm_mve_data_mode(scalar_mode, poly_uint64)` maps scalar element mode plus element count to an MVE vector machine mode.

## Control Flow

### Decrementing DLSTP Validation

`arm_mve_dlstp_check_dec_counter` starts with the VCTP operand register extracted from `vctp_insn` and searches for a decrement of the loop condition counter. It first checks `BB_END(loop->latch)` via `check_dec_insn`; if that fails, it searches for a single definition of `condcount` in the loop header with `df_bb_regno_only_def_find`.

The decrement must be a negative `PLUS` constant. Its absolute value drives two accepted cases:

- Decrement by `1`: IV analysis is run on the VCTP register, the VCTP IV step must match the number of VCTP lanes, and `arm_mve_check_reg_origin_is_num_elems` must prove that the iteration count came from the original element count.
- Decrement by the VCTP lane count: either `condcount` and the VCTP register are the same register, or the header must contain a simple copy from `condcount` to the VCTP register.

After counter-shape validation, the function validates loop exit shape. A constant condition must be zero and the header-ending jump condition must be `NE` or `GT`. A register condition requires a preheader with a single predecessor, a preceding compare against zero, and a jump-over condition of `LE`, `GT`, or `EQ`.

### Common DLSTP Loop Recognition

`arm_mve_loop_valid_for_dlstp` first finds the VCTP in `loop->header`, initializes RTL IV analysis, then reads the compare from the instruction before `BB_END(loop->header)`. It classifies compare operands as:

- constant vs register,
- register vs constant, or
- register vs register, in which case both IV steps are analyzed and exactly one operand must have zero step.

The nonconstant operand must be a register loop counter; the other operand must be a register or constant. A positive IV step dispatches to `arm_mve_dlstp_check_inc_counter`; a negative step dispatches to the decrementing helper in this chunk; a zero step rejects the loop.

### Doloop Prediction And Unrolling

`arm_predict_doloop_p` rejects when LOB is unavailable, optimization is disabled, the loop is not innermost, the loop body shape is not accepted by `arm_target_bb_ok_for_lob`, or the GIMPLE loop body contains a nonbuiltin call. It writes detailed dump messages when `TDF_DETAILS` is active.

`arm_loop_unroll_adjust` blocks unrolling only when MVE is enabled, the latch has the simple low-overhead-loop shape, and `arm_mve_loop_valid_for_dlstp` succeeds. Otherwise it preserves the requested unroll count.

### VPT-to-DLSTP Rewrite

`arm_attempt_dlstp_transform` is guarded by `dlstp_enabled`. It resolves the body block from the label's successor, checks loop metadata, validates the loop with `arm_mve_loop_valid_for_dlstp`, extracts the generated VPR predicate register, and uses the VCTP lane count as the returned decrement.

The body is scanned into a fresh sequence:

- labels and basic-block notes are skipped,
- ordinary notes and debug instructions are re-emitted,
- unsupported non-insns abort the transform,
- the VCTP instruction is omitted,
- instructions predicated by the VCTP VPR are checked for zero-lane propagation and emitted through `arm_emit_mve_unpredicated_insn_to_seq`,
- other instructions are rejected if they use the VCTP VPR directly or if they are MVE-predicable but cannot be validated for implicit predication by `arm_mve_impl_predicated_p`,
- accepted nonpredicated instructions are emitted with their original pattern.

On success, the old non-label, non-basic-block-note instructions are deleted, the new sequence is inserted after `BB_END(body)`, `simple_loop_desc(...)->niter_expr` is replaced with the original VCTP element count expression, `noloop_assumptions` is cleared, and the VCTP lane decrement is returned. Any validation failure returns `1`, which means fall back to scalar low-overhead loops.

### Selftests And Late Target Helpers

The CHECKING selftests iterate generated `all_architectures`, `all_cores`, and `all_fpus` data, using bitmap operations to assert extension ordering and FPU feature coverage. The remaining helpers are mostly straight-line target hook logic: stack protector guard selection, Thumb1 asm flag-output rejection, far branch string assembly, base-reg-class selection, mask-mode selection, `_BitInt` limb description, noce sequence recognition, TPIDR output, and vector mode lookup.

## State And Data

- DLSTP validation relies on RTL CFG state (`loop->header`, `loop->latch`, loop preheader), dataflow chains (`df_ref`, `DF_REG_DEF_CHAIN`, `df_bb_regno_only_def_find`), and IV analysis state initialized by `iv_analysis_loop_init`.
- The VPT-to-DLSTP transform mutates RTL instruction streams by building a sequence, deleting original body instructions, inserting the replacement, and updating `simple_loop_desc` fields.
- `props_zero_set` is a local `auto_vec<rtx_insn *>` tracking definitions whose vector tail lanes are known zero. It is accumulated in instruction order during the transform.
- `recog_data` and `insn_data` are used as global recognizer state by `arm_emit_mve_unpredicated_insn_to_seq` and `arm_mve_propagate_zero_pred_p`.
- Target-global flags and variables used here include `TARGET_HAVE_LOB`, `TARGET_HAVE_MVE`, `TARGET_COND_ARITH`, `TARGET_BIG_END`, `optimize`, `dump_file`, `dump_flags`, `dlstp_enabled`, `flag_unsafe_math_optimizations`, `flag_trapping_math`, `reload_completed`, `arm_stack_protector_guard`, and `target_thread_pointer`.
- Selftests operate over generated static tables: `all_architectures`, `all_cores`, `all_fpus`, `isa_num_bits`, and `ISA_ALL_FPU_INTERNAL`.

## Dependencies

Important helpers defined before this chunk include `arm_target_bb_ok_for_lob`, `arm_mve_get_vctp_lanes`, `arm_get_required_vpr_reg_param`, `arm_mve_get_loop_vctp`, `arm_mve_insn_predicated_by`, `arm_mve_load_store_insn_p`, `arm_last_vect_def_insn`, `arm_mve_impl_predicated_p`, `arm_mve_check_reg_origin_is_num_elems`, `arm_mve_dlstp_check_inc_counter`, and `check_dec_insn`.

This chunk also depends on GCC RTL/loop infrastructure: `rtx`, `rtx_insn`, `basic_block`, `loop`, `simple_loop_desc`, `single_set`, `PATTERN`, `SET_SRC`, `SET_DEST`, `XEXP`, `XVECEXP`, `GET_CODE`, `REG_P`, `CONST_INT_P`, `INTVAL`, `JUMP_P`, `INSN_P`, `NONDEBUG_INSN_P`, `FOR_BB_INSNS`, `FOR_BB_INSNS_SAFE`, `FOR_EACH_INSN_USE`, `FOR_EACH_MODE_IN_CLASS`, sequence emit/delete helpers, dataflow helpers, and bitmap/selftest helpers.

External consumers visible from local searches include:

- `thumb2.md`, which calls `arm_attempt_dlstp_transform`.
- `arm.md`, which calls `arm_gen_far_branch` and `arm_output_load_tpidr`.
- `arm.h`, which uses `arm_mode_base_reg_class`.
- MVE builtin code, which uses `arm_mve_data_mode`.
- Target hook macro definitions near the top of `arm.cc`, which bind prediction, unroll, mask-mode, `_BitInt`, stack-protector, and noce hooks to functions in this chunk.

## Risks And Edge Cases

- Several validation paths assume exact RTL shapes. For example, `arm_mve_loop_valid_for_dlstp` calls `XEXP(PATTERN(loop_cond), ...)` after only computing `loop_cond` from the previous nonnote instruction; malformed or unexpected RTL could ICE before returning `NULL`.
- In the decrement lane-count case, `df_bb_regno_only_def_find(loop->header, REGNO(vctp_reg))` is dereferenced through `DF_REF_INSN` without an explicit null check. The intended loop shape may guarantee it, but the local code does not.
- IV analysis calls in the constant/register compare cases do not check the boolean result before reading `cond_counter_iv.step`. The register/register branch checks step shapes later, but still does not directly check both `iv_analyze` return values.
- `arm_mve_check_reg_origin_is_num_elems` is outside this chunk but is central to correctness for unit-step loop counters. Any limitation or bug there directly affects both incrementing and decrementing validators.
- `arm_emit_mve_unpredicated_insn_to_seq` uses a fixed `rtx arr[8]` and a switch that supports one through seven operands. It rejects only by operand count difference, so the recognizer's operand mapping must keep `j` within the expected range.
- The "vuninit" drop path builds `move = gen_rtx_SET(arr[0], recog_data.operand[i])` before assigning `arr[0]` in the same block. This relies on `arr[0]` having already been populated by an earlier operand; otherwise it would use uninitialized local state.
- In `arm_mve_propagate_zero_pred_p`, inactive operand index `0` is not accepted because the check is `inactive_idx > 0`. That may be intentional because constraint `"0"` usually refers to a tied input, but it is a visible boundary condition.
- `arm_attempt_dlstp_transform` deletes and replaces the whole body once validation succeeds. It preserves labels and basic-block notes but re-emits other notes/debug patterns, so correctness depends on sequence emission preserving enough metadata and on the body being the single simple block assumed by earlier low-overhead-loop checks.
- `arm_attempt_dlstp_transform` updates `niter_expr` using `PATTERN(vctp_insn)` after deleting the original `vctp_insn` from the body. The `rtx_insn *` remains available as an object at that point, but this is a delicate lifetime/order dependency.
- In `arm_test_cpu_arch_data`, the CPU loop initializes `target_isa` from `arch->common.isa_bits` even though the preceding architecture loop has ended. If `arch` is at the sentinel, this may be intentional due to surrounding generated table structure or may be a latent selftest bug; it is unresolved within this chunk.
- The noce profitability recognizers are explicitly heuristic. They only accept simple sequences shaped as optional register copies followed by an arithmetic/compare/if-then-else or compare/if-then-else pattern.
- `arm_bitint_type_info` rejects all big-endian targets and uses `SImode` internally for `_BitInt(N > 64)` while reporting `DImode` as the ABI limb mode. Correctness depends on the middle-end honoring that split.

## Unresolved Cross-Chunk References

- The opening comment and the start of `arm_mve_dlstp_check_dec_counter` belong to the previous chunk; this chunk starts in the middle of the comment block.
- The incrementing-counter validator `arm_mve_dlstp_check_inc_counter` is called here but defined before the range.
- The implicit predication analysis called by `arm_attempt_dlstp_transform` is mostly defined before the range; this chunk only includes zero-lane propagation and the final transform loop.
- Hook macro setup for several functions in this chunk appears earlier in `arm.cc`; only `TARGET_RUN_TARGET_SELFTESTS`, `TARGET_DOCUMENTATION_NAME`, and `targetm` are locally visible here.
- Machine description call sites for `arm_attempt_dlstp_transform`, `arm_gen_far_branch`, and `arm_output_load_tpidr` are outside this file range.
- Generated declarations and garbage-collection metadata are supplied by the final `#include "gt-arm.h"`, whose contents are generated outside this source chunk.
