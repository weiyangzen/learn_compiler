# Research: sources/gcc/gcc/config/riscv/sifive-vector-builtins-bases.cc

## Purpose
This file implements the `function_base` objects that back SiFive custom vector intrinsics inside GCC's RISC-V vector builtin framework. It provides the semantic-to-RTL expansion layer for SiFive matrix multiply, narrowing clip, and coprocessor vector operations.

## Important APIs/Data Structures
- Namespace `riscv_vector`.
- Concrete `function_base` subclasses: `sf_vqmacc`, `sf_vqmaccu`, `sf_vqmaccsu`, `sf_vqmaccus`, template classes `sf_vfnrclip_x_f_qf` and `sf_vfnrclip_xu_f_qf`, and `sf_vc`.
- Expansion entry point: each class overrides `expand (function_expander &e)`.
- Policy hooks: `has_merge_operand_p`, `apply_mask_policy_p`, `use_mask_predication_p`, `can_be_overloaded_p`, `has_rounding_mode_operand_p`, `may_require_frm_p`, and `call_properties`.
- Static singleton objects and `bases::NAME` pointers bind names to implementations for the rest of the builtin generator.

## Control Flow
- `expand` methods inspect `e.op_info->op` and select specific backend instruction codes such as `code_for_pred_matrix_mul_plus_qoq`, `code_for_pred_matrix_mul_plus_dod`, `code_for_pred_sf_vfnrclip_x_f_qf`, and the many `code_for_sf_vc_*` forms.
- `sf_vqmacc*` classes branch on operand shape (`OP_TYPE_4x8x4` vs `OP_TYPE_2x8x2`) and choose signed/unsigned widening multiply-accumulate variants.
- `sf_vfnrclip*` classes are simpler: they always emit exact instructions keyed by an `UNSPEC_*` selector and vector mode.
- `sf_vc` is the largest dispatcher, switching over numerous operand pattern enumerators and tagging the call with `CP_USE_COPROCESSORS`.

## Dependencies
- Depends heavily on the generic RISC-V vector builtin infrastructure from `riscv-vector-builtins.h`, `riscv-vector-builtins-shapes.h`, and `riscv-vector-builtins-bases.h`.
- Uses RTL/codegen infrastructure such as `insn-codes.h`, `emit-rtl.h`, `optabs.h`, and `recog.h`.
- Requires matching instruction patterns and `code_for_*` generators in the machine description layer.

## Integration Points
- Consumed by the builtin registration pipeline driven from `.def` tables and public SiFive intrinsic headers.
- Bridges frontend intrinsic calls to exact backend instruction patterns.
- The `bases::` pointers declared here are referenced by generated builtin descriptors elsewhere in the vector framework.

## Risks
- The switch-heavy `sf_vc` expander is brittle: adding or renaming operand kinds requires synchronized changes in shapes, `.def` entries, and MD patterns.
- `gcc_unreachable()` branches mean missing operand-shape coverage fails hard rather than degrading gracefully.
- Misdeclared mask/merge/rounding policies would produce wrong overload sets or invalid generated calls.

## Test/Build Signals
- Compile-time failures arise quickly if `code_for_*` symbols or operand-type enums drift.
- Effective validation comes from SiFive vector intrinsic compile/codegen tests that exercise overload resolution and emitted instruction selection.
- Any mismatch between `.def` declarations and these base implementations tends to surface during builtin registration or intrinsic expansion tests.
