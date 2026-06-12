# Research: sources/gcc/gcc/config/arm/arm-mve-builtins-base.cc

## Purpose
This file is the concrete lowering registry for Arm MVE builtins. It defines custom `function_base` implementations for irregular intrinsics, uses reusable classes from `arm-mve-builtins-functions.h` for regular ones, and exports one singleton expander object per builtin family.

## Important APIs/data structures
- Custom expander classes include `vdupq_impl`, `vreinterpretq_impl`, `vuninitializedq_impl`, `vld1_impl`, `vst1_impl`, `vstrq_impl`, `vstrq_scatter_impl`, `vstrq_scatter_base_impl`, `vldrq_impl`, `vldrq_gather_impl`, `vldrq_gather_base_impl`, `vctpq_impl`, `vcvtq_impl`, `vcvtxq_impl`, `viddup_impl`, `vshlc_impl`, `vadc_vsbc_impl`, `vst24_impl`, `vld24_impl`, `mve_function_scalar_shift`, `mve_function_vpnot`, and `mve_function_vsetq_vgetq_lane`.
- A large macro layer (`FUNCTION_WITH_RTX_M_N`, `FUNCTION_WITH_M_N_R`, `FUNCTION_PRED_P_S_U`, etc.) reduces repetitive singleton definitions for regular builtin families.
- The exported registry objects are created through `FUNCTION(...)` and match declarations in `arm-mve-builtins-base.h`.

## Control flow
- Each expander inspects the current `function_expander` state, especially predicate kind, mode suffix, source/destination type suffixes, and whether memory and register modes match.
- Load/store classes choose between contiguous, gather/scatter, extending, truncating, base-update, and predicated insn codes.
- `viddup_impl`, `vstrq_scatter_base_impl`, `vldrq_gather_base_impl`, `vshlc_impl`, and `vadc_vsbc_impl` rewrite argument lists, dereference pointer arguments, synthesize temporary outputs, and write results back to memory after expansion.
- `vreinterpretq_impl` has both folding and RTL paths: it emits a `VIEW_CONVERT_EXPR` fold when possible and otherwise uses a dedicated insn.
- The bottom half of the file is effectively registration: it binds each symbolic builtin name to one expander object and its UNSPEC/RTX configuration.

## Dependencies
- GCC RTL and tree infrastructure, including `emit_insn`, `emit_move_insn`, `gen_rtx_SET`, `gen_reg_rtx`, and gimple folding helpers.
- MVE builtin framework headers and insn-code generators from `insn-codes.h`.
- Shared expander base classes from `arm-mve-builtins-functions.h`.

## Integration points
- This is the execution side of the MVE builtin pipeline: the shape layer chooses a form, the resolver chooses a declaration, and this file decides how that declaration expands.
- `arm-c.cc` reaches this machinery indirectly through `arm_mve::resolve_overloaded_builtin`.
- The `.def` inventory and this file must remain aligned so every builtin family has a valid expander.

## Risks
- Many expanders mutate argument order or materialize implicit state, especially carry/base-update forms; wrong index handling would miscompile rather than fail cleanly.
- Several operations read or write memory as part of expansion semantics, so `call_properties` must stay accurate for optimization legality.
- The macro-heavy registration block is difficult to audit; a wrong UNSPEC choice can affect only one suffix/predicate corner case.

## Test/build signals
- MVE ACLE tests that cover predication variants, writeback forms, gather/scatter addressing, carry-producing ops, and reinterpret folding are high-value signals.
- Compiler assertions or wrong-code regressions are more likely than simple compile failures because the file mostly composes already-declared helpers.
