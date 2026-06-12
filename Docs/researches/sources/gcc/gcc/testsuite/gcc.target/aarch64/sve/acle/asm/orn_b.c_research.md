# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/orn_b.c

## Purpose
This file verifies predicate logical lowering for `svorn_b_z`. The test focuses on compact predicate-only wrappers and confirms that GCC emits the exact SVE predicate instruction sequence expected for tied and untied operands.

## Important APIs/Data Structures
- Harness macros used here: `TEST_UNIFORM_P`.
- ACLE intrinsics exercised: `svorn_b_z`, `svorn_z`.
- Types visible in the test surface: None beyond the generic SVE test harness..

## Control Flow
Every generated function is one predicate logical operation followed by `ret`. The only control-flow-like variation is operand aliasing: tied cases update `p0` in place, while untied cases prove that the compiler can source from a different predicate register without inserting extra work.

## Dependencies
- `test_sve_acle.h` provides the `TEST_*` macro harness, fixed register naming conventions, and ACLE declaration context.
- The backend must support SVE predicate and vector logical instructions for the lane width encoded by the intrinsic name.

## Integration Points
- It connects the ACLE logical intrinsic family to backend pattern selection for predicate or vector logical instructions, especially when inactive-lane semantics require `movprfx` or when immediates can use specialized OR encodings.

## Risks
- Predicate-register allocation is the main failure mode. A small change in how GCC copies or aliases predicate registers can cause a regex mismatch even when semantics stay correct.

## Test/Build Signals
- 31 lines in the source file
- 3 macro-generated test cases
- primary harness macros: `TEST_UNIFORM_P`
- includes: `"test_sve_acle.h"`
- observed key mnemonics: `orn`, `ret`
- pass/fail signal is the `check-function-bodies` DejaGnu match against the regex comments rather than runtime execution
