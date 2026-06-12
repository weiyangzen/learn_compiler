# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bool2.h

## Purpose
This header contains the reusable boolean-operation kernels instantiated by the `bool2-*` wrappers.

## Important APIs/Data Structures
- Defined entry points: `arg1`, `arg2`, `arg3`, `arg4`, `arg5`, `arg6`, `arg7`, `arg8`, `arg9`, `arg10`, `arg11`, `arg12`, and 14 more.
- Key builtins/intrinsics: None in this file.
- Data layout notes: Fixed arrays hold input fixtures or expected lane patterns. The header acts as a reusable source template instantiated by multiple target wrappers.

## Control Flow
The header is a bank of tiny helper functions. Each helper computes one logical form and writes the result through a pointer so includer translation units can expose the backend’s preferred instruction sequence under different target options.

## Dependencies
There are no notable source-level dependencies beyond the default testsuite harness.

## Integration Points
The file integrates directly with the GCC testsuite harness without extra local glue.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: helper/include source.
