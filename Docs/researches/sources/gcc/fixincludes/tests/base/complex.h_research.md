# Research: sources/gcc/fixincludes/tests/base/complex.h

## Purpose
This fixture aggregates expected output for `complex.h` fixes on AIX and HP-UX. It verifies that problematic `_Complex_I` definitions are replaced with a GCC-compatible imaginary constant expression.

## Important APIs/Data Structures
- Guard macros under test:
  `AIX_COMPLEX_CHECK`
  `HPUX_IMAGINARY_I_CHECK`
- Rewritten macro in both cases:
  `#define _Complex_I (__extension__ 1.0iF)`

## Control Flow
1. Each test guard independently exposes the normalized `_Complex_I` definition.
2. There is no interaction between the sections beyond sharing the same replacement result.

## Dependencies
- Derived from `inclhack.def` rules `aix_complex` and `hpux_imaginary_i`.
- Depends on GCC’s support for `__extension__` and imaginary literal syntax.

## Integration Points
- This is a multi-platform regression artifact for one semantic issue: vendor-specific `_Complex_I` definitions that are unsuitable for GCC.
- It demonstrates that distinct source rules can converge on identical transformed text.

## Risks
- Shared output from different originating rules can obscure which platform-specific rule regressed if the fixture changes.
- Complex-number macro semantics are compiler-sensitive and historically fragile.

## Test/Build Signals
- The two check macros are the direct signals.
- The normalized `_Complex_I` definition is the expected fixed output.
- Generated preamble indicates `fixincludes` output.
