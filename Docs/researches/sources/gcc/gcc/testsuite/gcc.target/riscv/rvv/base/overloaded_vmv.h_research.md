# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/overloaded_vmv.h

## Purpose
This header exercises overloaded move APIs including whole-vector copies, tail-undisturbed copies, scalar extraction, and scalar insertion. It includes riscv_vector.h as its only direct dependency surface. The main callable surface is test_vmv_v_v_i8m1, test_vmv_v_v_i8m1_tu, test_vmv_v_v_f16m1, test_vmv_v_v_f16m1_tu, test_vmv_x_s_i8m1_i8, test_vmv_s_x_i8m1_tu. The RVV behavior is expressed through intrinsics such as __riscv_vmv_s_tu, __riscv_vmv_v, __riscv_vmv_v_tu, __riscv_vmv_x.

## Important APIs and Data Structures
- Defined functions/helpers: `test_vmv_v_v_i8m1`, `test_vmv_v_v_i8m1_tu`, `test_vmv_v_v_f16m1`, `test_vmv_v_v_f16m1_tu`, `test_vmv_x_s_i8m1_i8`, `test_vmv_s_x_i8m1_tu`.
- Key RVV types or data structures: `vfloat16m1_t`, `vint8m1_t`.
- Key intrinsic/API surface: `__riscv_vmv_s_tu`, `__riscv_vmv_v`, `__riscv_vmv_v_tu`, `__riscv_vmv_x`.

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
