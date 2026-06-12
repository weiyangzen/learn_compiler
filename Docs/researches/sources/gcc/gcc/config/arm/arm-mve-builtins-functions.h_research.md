# Research: sources/gcc/gcc/config/arm/arm-mve-builtins-functions.h

## Purpose
This header defines reusable `function_base` subclasses for MVE builtin lowering. It is the semantic toolkit used by `arm-mve-builtins-base.cc` to describe common expansion patterns such as unspec-based vector ops, tuple loads/stores, extending loads, truncating stores, and predicate-sensitive exact-insn mappings.

## Important APIs/data structures
- `quiet<T>` overrides `call_properties` to mark selected operations as side-effect-free even when floating-point suffixes exist.
- `unspec_based_mve_function_base` stores RTX/UNSPEC mappings for signed, unsigned, floating, `_n`, `_m`, and `_m_n` variants and provides `expand_unspec`.
- Specialized derived classes handle common mapping patterns:
  - `unspec_based_mve_function_exact_insn`
  - `unspec_mve_function_exact_insn`
  - `unspec_mve_function_exact_insn_pred_p`
  - `unspec_mve_function_exact_insn_vshl`
  - `unspec_based_mve_function_exact_insn_vbic`
  - `unspec_based_mve_function_exact_insn_vorn`
  - `unspec_based_mve_function_exact_insn_vcmp`
  - `unspec_mve_function_exact_insn_rot`
  - `unspec_mve_function_exact_insn_vmull`
  - `unspec_mve_function_exact_insn_vmull_poly`
- Memory-oriented helpers `multi_vector_function`, `full_width_access`, `load_extending`, and `store_truncating` compute tuple width, memory scalar types, and memory vector modes.
- `FUNCTION(NAME, CLASS, ARGS)` instantiates hidden static objects and exports them as `arm_mve::functions::NAME`.

## Control flow
- Most expanders branch first on predicate kind (`PRED_none`, `PRED_m`, `PRED_x`, or `PRED_p`) and then on mode suffix (`MODE_none`, `MODE_n`, `MODE_r`).
- `expand_unspec` centralizes the selection of the correct insn code builder and dispatches to `use_exact_insn`, `use_cond_insn`, or `use_pred_x_insn`.
- Comparison expanders additionally down-convert predicate register results to `HImode`.
- Memory helpers do not emit code directly; they parameterize later expanders by defining memory type/mode behavior.

## Dependencies
- Depends on `arm-protos.h` and the wider MVE builtin framework types: `function_base`, `function_instance`, `function_expander`, `type_suffixes`, and various `code_for_mve_*` helpers.
- Requires insn code enums and ARM mode helpers generated elsewhere in GCC.

## Integration points
- Used extensively by `arm-mve-builtins-base.cc` to avoid per-builtin boilerplate.
- Supplies memory-layout semantics that the shape layer can expose in intrinsic signatures.
- The `FUNCTION` macro is the mechanism that populates the registry declared in `arm-mve-builtins-base.h`.

## Risks
- The class hierarchy encodes many suffix/predicate combinations with `gcc_unreachable()` guards; shape-generation bugs can turn into hard compiler aborts.
- UNSPEC/RTX mappings are dense and repetitive, so copy-paste mistakes can silently mislower one variant while leaving others correct.
- Memory mode inference in `load_extending` and `store_truncating` is central to type safety for gather/scatter and narrowing/widening operations.

## Test/build signals
- MVE code generation tests that compare `_m`, `_x`, `_n`, `_r`, and `_p` variants are the main validation.
- Build failures usually appear as bad insn-code selection or missing helper declarations.
- Predicate and comparison tests are particularly useful because they exercise the HImode conversion special cases.
