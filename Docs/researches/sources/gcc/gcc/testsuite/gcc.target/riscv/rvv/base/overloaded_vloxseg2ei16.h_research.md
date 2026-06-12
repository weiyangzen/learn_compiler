# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/overloaded_vloxseg2ei16.h

## Purpose
This header defines ordered indexed segmented load helpers through the overloaded `__riscv_vloxseg2ei16` API, covering masking and tail-policy variants. It includes riscv_vector.h as its only direct dependency surface. The main callable surface is test_vloxseg2ei16_v_f64m4x2, test_vloxseg2ei16_v_f64m4x2_m, test_vloxseg2ei16_v_f64m4x2_tum, test_vloxseg2ei16_v_f64m4x2_tumu, test_vloxseg2ei16_v_f64m4x2_mu, test_vloxseg2ei16_v_f64m4x2_tu. The RVV behavior is expressed through intrinsics such as __riscv_vloxseg2ei16, __riscv_vloxseg2ei16_mu, __riscv_vloxseg2ei16_tu, __riscv_vloxseg2ei16_tum, __riscv_vloxseg2ei16_tumu.

## Important APIs and Data Structures
- Defined functions/helpers: `test_vloxseg2ei16_v_f64m4x2`, `test_vloxseg2ei16_v_f64m4x2_m`, `test_vloxseg2ei16_v_f64m4x2_tum`, `test_vloxseg2ei16_v_f64m4x2_tumu`, `test_vloxseg2ei16_v_f64m4x2_mu`, `test_vloxseg2ei16_v_f64m4x2_tu`.
- Key RVV types or data structures: `vbool16_t`, `vfloat64m4x2_t`, `vuint16m1_t`.
- Key intrinsic/API surface: `__riscv_vloxseg2ei16`, `__riscv_vloxseg2ei16_mu`, `__riscv_vloxseg2ei16_tu`, `__riscv_vloxseg2ei16_tum`, `__riscv_vloxseg2ei16_tumu`.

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
