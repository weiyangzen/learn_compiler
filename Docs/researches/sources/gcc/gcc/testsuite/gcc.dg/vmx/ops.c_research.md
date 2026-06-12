# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/ops.c

## Purpose
This is a compile-only VMX/AltiVec API coverage test. It exercises a very large cross-product of overloaded `vec_*` and `vec_v*` builtins across boolean, integer, pixel, and floating-point vector types to prove that the front end accepts the signatures and resolves the expected builtin overloads when compiling with `-maltivec -mabi=altivec -mno-vsx`.

## Important APIs/data structures
- `#include <altivec.h>` supplies the overloaded VMX intrinsic surface.
- The file declares a dense set of `extern` scalars, pointers, and vector pointers such as `var_vec_b8`, `var_vec_s16`, `var_vec_u32`, `var_vec_f32`, `var_vec_p16`, and result sinks like `var_cc24f`, `var_cc26t`, and `var_volatile_vec_u16`.
- Thirty-eight functions `f0` through `f37` each emit assignment expressions that store builtin results through those extern sinks.
- The intrinsic inventory spans compares (`vec_any_*`, `vec_all_*`, `vec_cmp*`), loads/stores (`vec_ld`, `vec_lvx`, `vec_st`, `vec_ste`, `vec_stl`, `vec_stvx`), permutes/selects (`vec_perm`, `vec_sel`, `vec_sld`, `vec_vsldoi`), arithmetic (`vec_add*`, `vec_sub*`, `vec_avg`, `vec_sum*`), conversions (`vec_ctf`, `vec_cts`, `vec_ctu`), packing/unpacking, splats, rotates, and legacy `vec_v*` spellings.

## Control flow
- There is no runtime harness and no `main`.
- Each `fN` function is straight-line code only.
- The file progresses by result type family: condition-code style predicates first, then boolean vectors, floating-point vectors, pixel vectors, signed/unsigned integer vectors, scalarized stores, and miscellaneous VMX state operations.
- Success means the compiler parses, type-checks, and lowers every expression without a diagnostic under the requested target options.

## Dependencies
- Hard dependency on PowerPC VMX support in `altivec.h`.
- Depends on GNU vector overloading behavior and lax conversion mode enabled by `-flax-vector-conversions`.
- Depends on the declared extern symbols only as type anchors and assignment targets; no definitions are required for compile-only coverage.

## Integration points
- Integrates with the GCC testsuite `gcc.dg/vmx` target-specific builtin coverage.
- Acts as a stress case for AltiVec builtin declarations, overload resolution, and target gating in the C front end.
- The `dg-options` line explicitly disables VSX so failures isolate classic VMX handling rather than mixed VMX/VSX code paths.

## Risks
- Because it is compile-only, it cannot detect semantic miscompilations at runtime; it mainly catches signature regressions and rejected forms.
- The file is intentionally broad and generated-looking, so a failure can point to a whole overload family instead of one minimal reproducer.
- Its reliance on deprecated spellings and lax conversions means target header changes or stricter typing rules can break many lines at once.

## Test/build signals
- `dg-do compile`.
- `dg-options "-maltivec -mabi=altivec -std=gnu99 -mno-vsx -Wno-deprecated -flax-vector-conversions"`.
- No `dg-final` scans: the pass condition is a clean compile of all builtin call forms.
