# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/cv-mac-fail-compile-mulhhurn.c

## Purpose
Acts as a negative compile test for CORE-V intrinsics, confirming the front end rejects unsupported builtins or invalid operand forms when the required extension is absent or the arguments are out of contract.

## Important APIs/Data Structures
- Test entry points: `main`. These are the observable units the DejaGnu harness compiles or executes.
- Key builtins/intrinsics: `__builtin_riscv_cv_mac_mulhhuRN`. They are the primary backend hooks under test.
- External state: `res1`, `res2`, `res3`, `res4`, `res5`. The file uses these declarations to keep code generation visible without needing full definitions in the test source.
- Notable types/data shapes: `uint32_t`, `int`, `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.
- Headers consumed: `stdint.h`. These headers expose target-specific intrinsic declarations or standard types used by the test.

## Control Flow
The file is organized around a single test function, `main`, whose body is intentionally small so one code-generation or optimization decision stays isolated. The body contains 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s).

## Dependencies
- Header dependencies: `stdint.h`.
- Effective-target gating: `{ dg-require-effective-target cv_mac }`.
- Skip conditions: `{ dg-skip-if "Skip LTO tests of builtin compilation" { *-*-* } { "-flto" } }`.
- Compiler options under test: `{ dg-options "-march=rv32i_xcvmac -mabi=ilp32" }`.
- Backend entry points: `__builtin_riscv_cv_mac_mulhhuRN`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. At the compiler boundary it exercises target hooks through `__builtin_riscv_cv_mac_mulhhuRN`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.
- Vendor-extension tests are exposed to churn in builtin spelling or availability rules, which can cause front-end and backend failures that look similar but originate in different compiler layers.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-march=rv32i_xcvmac -mabi=ilp32" }`.
- Required targets/features: `{ dg-require-effective-target cv_mac }`.
- Skip rules: `{ dg-skip-if "Skip LTO tests of builtin compilation" { *-*-* } { "-flto" } }`.
- Diagnostics: 2 expected error annotation(s).
