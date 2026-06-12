# Research: sources/gcc/gcc/testsuite/jit.dg/test-abi.c

## Purpose
This compile-only libgccjit testcase verifies that an exported function can be tagged with the x86-64 Microsoft ABI attribute and that the emitted assembler reflects the altered calling convention.

## Important APIs/Data Structures
- Defines `TEST_COMPILING_TO_FILE` with assembler output kind.
- Uses `gcc_jit_function_add_attribute(func_t, GCC_JIT_FN_ATTRIBUTE_X86_MS_ABI)`.
- Builds exported function `t(int x, int y)` returning `x * y`.
- Relies on `harness.h` file-output path and dejagnu `dg-final` assembler checks.

## Control Flow
- `create_code` constructs a single function and one return block.
- The harness compiles the context to an assembler file rather than executing JITted code.
- Dejagnu then inspects the generated assembly for ABI-specific register usage.

## Dependencies
- Depends on libgccjit C API and `harness.h`.
- Target-restricted to `x86_64-*-*`.

## Integration Points
- Connects the public ABI-attribute enum in libgccjit to GCC backend calling-convention lowering.
- Uses file-based verification rather than runtime behavior because ABI differences are most visible in assembly.

## Risks
- Highly target-specific; register expectations are not portable.
- Backend codegen changes that preserve semantics but alter exact assembly patterns could require test updates.

## Test/Build Signals
- `dg-do compile` and assembler regex checks are the main signals.
- Success means the output file exists and contains the expected MS ABI register move pattern.
