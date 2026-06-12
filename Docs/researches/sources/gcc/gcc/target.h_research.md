# Research: sources/gcc/gcc/target.h

## Purpose
`target.h` defines the machine-independent shape of GCC's target interface. It collects common enums, helper structs, and the generated `struct gcc_target` hook table so middle-end code can ask target-specific questions through one typed object instead of scattered preprocessor macros.

## Important APIs/data structures
- `cumulative_args_t` wraps backend `CUMULATIVE_ARGS` state and, in checking builds, carries a magic tag for type validation.
- `bitint_info` plus `enum bitint_ext` describe how `_BitInt(N)` values are split into ABI limbs and whether high bits are defined, partially extended, or undefined.
- `enum by_pieces_operation`, `vect_cost_for_stmt`, `vect_cost_model_location`, `type_context_kind`, `poly_value_estimate_kind`, `spill_cost_type`, and `frame_cost_type` define the argument vocabulary used by later target hooks.
- The `DEFHOOK*` macro expansion over `target.def` materializes `struct gcc_target targetm`, the central dispatch table for all backend hooks.
- Inline helpers `estimated_poly_value`, `mode_can_transfer_bits`, `omp_type_context`, `get_cumulative_args`, and `pack_cumulative_args` provide common target-aware utilities used throughout GCC.

## Control flow
The file itself does not execute logic beyond small inline helpers. Its main flow is compile-time: include prerequisite machine descriptions, define shared types, expand `target.def` into the hook table layout, and expose helpers that route runtime queries through `targetm`. In checking builds, `get_cumulative_args` asserts that packed call-state objects came from the matching target hook family.

## Dependencies
It depends directly on generated and target-description headers such as `insn-codes.h`, `tm.h`, and `hard-reg-set.h`. The hook table expansion relies on `target.def`, and many forward declarations point at GCC subsystems including loops, vectorization, calls, alias analysis, and function ABI handling.

## Integration points
Every backend defines `targetm` using `TARGET_INITIALIZER` from `target-def.h` and selectively overrides members. Middle-end code includes this header to consult hooks for calling convention rules, vector modes, address spaces, cost modeling, exception handling, by-pieces expansion, and many other target-sensitive decisions.

## Risks
Because the file is the contract between machine-independent and machine-dependent code, mismatched hook signatures or incorrect `CUMULATIVE_ARGS` packing can produce silent ABI bugs. The inline helpers also assume callers understand when estimates are approximate versus correctness-critical, especially for `estimated_poly_value`.

## Test/build signals
This header is foundational: successful GCC builds require it to compile in many translation units. Checking builds add extra validation around `cumulative_args_t`, so bootstrap and tests run with `CHECKING_P` are the main signal that hook packing and interface assumptions remain consistent.
