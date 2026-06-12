# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/overloaded_vfadd.h

## Purpose
This header defines helper functions around overloaded `__riscv_vfadd` entry points, including masked and rounding-mode forms, to verify C overload dispatch for floating-point vector addition. It includes riscv_vector.h as its only direct dependency surface. The main callable surface is test_vfadd_vv_f16mf4, test_vfadd_vv_f16mf4_m, test_vfadd_vv_f16mf4_tu, test_vfadd_vv_f16mf4_tum, test_vfadd_vv_f16mf4_tumu, test_vfadd_vv_f16mf4_mu plus 6 additional helpers. The RVV behavior is expressed through intrinsics such as __riscv_vfadd, __riscv_vfadd_mu, __riscv_vfadd_tu, __riscv_vfadd_tum, __riscv_vfadd_tumu.

## Important APIs and Data Structures
- Defined functions/helpers: `test_vfadd_vv_f16mf4`, `test_vfadd_vv_f16mf4_m`, `test_vfadd_vv_f16mf4_tu`, `test_vfadd_vv_f16mf4_tum`, `test_vfadd_vv_f16mf4_tumu`, `test_vfadd_vv_f16mf4_mu`, `test_vfadd_vv_f16mf4_rm`, `test_vfadd_vv_f16mf4_rm_m`, `test_vfadd_vv_f16mf4_rm_tu`, `test_vfadd_vv_f16mf4_rm_tum`, plus 2 more with the same pattern.
- Key RVV types or data structures: `vbool64_t`, `vfloat16mf4_t`.
- Key intrinsic/API surface: `__riscv_vfadd`, `__riscv_vfadd_mu`, `__riscv_vfadd_tu`, `__riscv_vfadd_tum`, `__riscv_vfadd_tumu`.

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
