# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bool3.h

## Purpose
This header defines reusable 128-bit logical-operation kernels plus inline-assembly hooks that force a specific register class.

## Important APIs/Data Structures
- Defined entry points: `ptr1`, `ptr2`, `ptr3`, `ptr4`, `ptr5`, `ptr6`, `ptr7`, `ptr8`, `ptr9`, `ptr10`, `ptr11`, `ptr12`, and 1 more.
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
