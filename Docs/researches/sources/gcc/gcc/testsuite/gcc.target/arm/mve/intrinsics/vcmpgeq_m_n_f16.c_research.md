# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vcmpgeq_m_n_f16.c

## Purpose
This file is a GCC ARM MVE testsuite case for the `vcmpgeq_m_n_f16` intrinsic family. It compiles small wrappers around greater-than-or-equal compare intrinsics and checks that GCC lowers them to the expected assembler form instead of emitting fallback or undefined instructions.

## Important APIs/Data Structures
- `arm_mve.h` supplies the MVE vector and predicate types used by the wrappers.
- Intrinsics under test: `vcmpgeq_m_n_f16`, `vcmpgeq_m`.
- Return/data types exercised: `mve_pred16_t`.
- `mve_pred16_t` carries the lane predicate for masked or `_x` forms and for compare results.
- Wrapper functions are intentionally tiny so `check-function-bodies` can match the generated instruction sequence directly.

## Control Flow
- DejaGnu directives constrain the test to the relevant ARM MVE target and force `-O2` so intrinsic expansion is visible in optimized output.
- The translation unit includes `arm_mve.h`, exposes C linkage when compiled as C++, and defines one wrapper per spelling being tested.
- Each wrapper immediately returns the intrinsic result, keeping control flow linear and making the backend instruction selection the only behavior under test.
- Function-level flow:
- `foo` returns `mve_pred16_t`, takes `float16x8_t a, float16_t b, mve_pred16_t p`, calls `vcmpgeq_m_n_f16(a, b, p)`, and expects `vcmpt.f16 ge, <qreg>, <reg-or-annotation><reg-or-annotation>`.
- `foo1` returns `mve_pred16_t`, takes `float16x8_t a, float16_t b, mve_pred16_t p`, calls `vcmpgeq_m(a, b, p)`, and expects `vcmpt.f16 ge, <qreg>, <reg-or-annotation><reg-or-annotation>`.
- `foo2` returns `mve_pred16_t`, takes `float16x8_t a, mve_pred16_t p`, calls `vcmpgeq_m(a, 1.1, p)`, and expects `vcmpt.f16 ge, <qreg>, <reg-or-annotation><reg-or-annotation>`.

## Dependencies
- Effective target gate: `arm_v8_1m_mve_fp_ok`.
- Added target options: `arm_v8_1m_mve_fp`.
- Optimization level: `-O2`.
- The file depends on GCC's ARM MVE intrinsic headers, overload resolution, and ARM backend instruction selection.
- The `extern "C"` guard keeps symbol names stable when the tests are compiled as C++.

## Integration Points
- This source plugs into the GCC testsuite under `gcc.target/arm/mve/intrinsics`, where DejaGnu drives compilation and final assembler scans.
- It integrates front-end intrinsic spelling checks with backend opcode verification by pairing typed wrappers with generic overloaded aliases when available.
- Expected backend signal: `vcmpt.f16 ge, <qreg>, <reg-or-annotation><reg-or-annotation>`.
- Includes masked forms, so the expected assembly usually stages `p0` and relies on predicated MVE execution.
- Exercises the scalar-immediate or scalar-register operand form rather than a second vector operand.
- Adds a constant-argument wrapper to check overloaded intrinsic resolution when a literal is passed directly.

## Risks
- The test is assembly-pattern based, so backend mnemonic, predication, or register-allocation changes can break it even when semantics are still correct.
- Overloaded alias wrappers rely on `arm_mve.h` selecting the same builtin as the fully typed spelling; header regressions would surface here.
- Predicate-driven variants are sensitive to whether GCC materializes `p0` and preserves the expected `vpst`/predicate flow.
- Compare tests also depend on moving the predicate result back out of `p0`, so failures may come from result materialization rather than the compare itself.
- FP-enabled variants only run when MVE floating-point support is available; missing FP capability skips the test rather than exercising the intrinsic.

## Test/Build Signals
- `dg-require-effective-target arm_v8_1m_mve_fp_ok` prevents unsupported targets from running the case.
- `dg-add-options arm_v8_1m_mve_fp` and `dg-additional-options "-O2"` set the compilation mode.
- `dg-final { check-function-bodies "**" "" }` checks the emitted function bodies against the inline regex comments.
- `dg-final { scan-assembler-not "__ARM_undef" }` ensures the intrinsic expansion does not degenerate into an undefined helper sequence.
- The file is compile-only: there is no runtime harness, so passing means the generated assembly matches the encoded expectations.
