# Research: sources/gcc/gcc/testsuite/jit.dg/test-variable-attribute.c
## Purpose
Checks string-valued variable attributes, specifically hidden visibility on one exported global while leaving another public.

## Important APIs/Data Structures
Creates exported globals `PRIVATE` and `PUBLIC`, applies `gcc_jit_lvalue_add_string_attribute(..., GCC_JIT_VARIABLE_ATTRIBUTE_VISIBILITY, "hidden")` to the first, and initializes both with constant rvalues.

## Control Flow
`create_code` declares the two globals, attaches hidden visibility to `PRIVATE`, and sets initial values `42` and `12`. There is no runtime verifier; the test compiles to assembler and scans directives.

## Dependencies
Depends on `libgccjit.h` and `harness.h`, with `x86_64` compile-only coverage.

## Integration Points
This is a variable-metadata propagation test from libgccjit IR into the final object-format visibility directives.

## Risks
Visibility attributes are platform-specific and can be dropped or rendered differently across backends. The test intentionally uses different expected patterns for Darwin and non-Darwin.

## Test/Build Signals
The assembler must exist, mark `PRIVATE` hidden/private-extern, keep it global, and avoid applying the same hidden markers to `PUBLIC`.
