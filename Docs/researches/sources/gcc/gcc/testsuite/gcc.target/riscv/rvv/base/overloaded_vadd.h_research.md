# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/overloaded_vadd.h

## Purpose
This header defines small helper functions that exercise the overloaded `__riscv_vadd` front-end API across unmasked, masked, tail-undisturbed, mask-undisturbed, and scalar/vector forms. It includes riscv_vector.h as its only direct dependency surface. The main callable surface is test_vadd_vv_i8m1, test_vadd_vx_i8m1, test_vadd_vv_i8m1_m, test_vadd_vx_i8m1_m, test_vadd_vv_i8m1_tu, test_vadd_vx_i8m1_tu plus 6 additional helpers. The RVV behavior is expressed through intrinsics such as __riscv_vadd, __riscv_vadd_mu, __riscv_vadd_tu, __riscv_vadd_tum, __riscv_vadd_tumu.

## Important APIs and Data Structures
- Defined functions/helpers: `test_vadd_vv_i8m1`, `test_vadd_vx_i8m1`, `test_vadd_vv_i8m1_m`, `test_vadd_vx_i8m1_m`, `test_vadd_vv_i8m1_tu`, `test_vadd_vx_i8m1_tu`, `test_vadd_vv_i8m1_tum`, `test_vadd_vx_i8m1_tum`, `test_vadd_vv_i8m1_mu`, `test_vadd_vx_i8m1_mu`, plus 2 more with the same pattern.
- Key RVV types or data structures: `vbool8_t`, `vint8m1_t`.
- Key intrinsic/API surface: `__riscv_vadd`, `__riscv_vadd_mu`, `__riscv_vadd_tu`, `__riscv_vadd_tum`, `__riscv_vadd_tumu`.

## Control Flow
- Control flow is straight-line: the file mostly defines wrappers or a minimal function body so codegen can be checked deterministically.

## Dependencies
- Direct includes: `riscv_vector.h`.
- `riscv_vector.h` is the critical dependency because it defines the RVV intrinsic names, vector typedefs, tuple types, and policy-specific overloads referenced by the test.

## Integration Points
- Primary integration point: the GCC RISC-V RVV intrinsic front end, which must parse the source types and builtins under the `dg-options` target profile.
- Backend integration is exercised through instruction families such as `riscv`.

## Risks
- The main risk is silent behavior drift in intrinsic lowering or optimizer interaction, because these tests are small and rely on targeted patterns rather than broad end-to-end coverage.

## Test and Build Signals
- The file is a compile-only smoke regression with no extra harness signals beyond successful compilation under the listed target flags.
