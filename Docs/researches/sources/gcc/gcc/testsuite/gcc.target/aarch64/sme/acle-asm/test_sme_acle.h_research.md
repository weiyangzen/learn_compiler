# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/acle-asm/test_sme_acle.h

## Purpose
shared helper header for the SME ACLE assembly tests; it selects default streaming-mode macros and defines the `TEST_*` wrappers that expand into small callable test functions.

## Important APIs/Data Structures
- Macro surface: `TEST_SME_ACLE_H`, `TEST_LOAD_ZA`, `PROTO`, `INVOKE`, `TEST_STORE_ZA`, `TEST_LOAD_ZA_NOPRED`, `TEST_STORE_ZA_NOPRED`, `TEST_READ_ZA`, and related helpers.
- Key intrinsics/builtins: `sve`, `void`, `svbool_t`.

## Control Flow
- There is no runtime flow in the header. Preprocessor conditionals choose default streaming-mode macros, then helper macros expand user snippets into small test functions that call `INVOKE` and optionally return a vector result.

## Dependencies
- Includes: `../../sve/acle/asm/test_sve_acle.h`, `arm_sme.h`.
- SME ACLE headers and builtin definitions are required for parsing the vector, ZA, and streaming-mode operations used in the testcase.

## Integration Points
- The file integrates mainly with GCC’s testsuite harness rather than with reusable project code.

## Risks
- The main risk is unintentional drift between the testcase intent and the exact backend pattern it is supposed to pin down.

## Test/Build Signals
- The build signal is primarily whether the file parses and lowers successfully under the GCC testsuite configuration for AArch64 SME.
