# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/nmls_f64.c

## Purpose
This file is an AArch64 SVE ACLE code-generation test for the `svnmls_f64_m` family on 64-bit floating-point lanes. It checks that GCC lowers typed and overloaded forms to the expected fused floating-point instruction shapes, including register-tied, untied, scalar-lane, immediate, and predicate-materialization cases.

## Important APIs/Data Structures
- Harness macros used here: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`.
- ACLE intrinsics exercised: `svnmls_f64_m`, `svnmls_m`, `svnmls_n_f64_m`, `svnmls_f64_z`, `svnmls_z`, `svnmls_n_f64_z`, `svnmls_f64_x`, `svnmls_x`, `svnmls_n_f64_x`, `svptrue_b64`.
- Types visible in the test surface: `svfloat64_t`, `double`.

## Control Flow
Macro-generated wrappers are straight-line. Each test optionally copies operands with `mov`/`movprfx`, may materialize a scalar operand with `mov` or `fmov`, emits one fused arithmetic instruction, and returns. Tied and untied variants force different register-allocation paths, while `_z` cases require explicit zeroing `movprfx` setup. Final cases also materialize an all-true predicate with `svptrue_*` and verify that it can be consumed inline.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- The file relies on the AArch64 SVE instruction selector recognizing the typed ACLE builtin and choosing the matching arithmetic encoding.

## Integration Points
- The file cross-checks typed ACLE entry points against overloaded/generic forms, for example `svnmls_f64_m`, `svnmls_n_f64_m` versus `svnmls_m`, `svnmls_z`.
- It exercises operand tying, `movprfx` insertion, and alternate instruction forms such as `fnmad` that arise from operand reordering, making it a direct regression target for register allocation and FMA canonicalization.

## Risks
- The regexes are intentionally tight around `movprfx`, operand order, and alternative `fnmla`/`fnmad` spellings, so otherwise-correct scheduling or canonicalization changes can break the test.
- Scalar duplication from registers like `s4`/`d4` or immediates like `2.0` is part of the contract here; any change in how GCC materializes those operands can invalidate the expected body.

## Test/Build Signals
- 399 lines in the source file
- 35 macro-generated test cases
- primary harness macros: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`
- includes: `"test_sve_acle.h"`
- observed key mnemonics: `fnmls`, `ret`, `mov`, `movprfx`, `fmov`, `fnmsb`, `ptrue`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
