# Research: sources/gcc/fixincludes/tests/base/bits/fenv.h

## Purpose
This fixture records the expected output of the Linux/glibc `feraiseexcept_nosse_divbyzero` and `feraiseexcept_nosse_invalid` fixes. It ensures SSE-specific inline assembly is wrapped with non-SSE fallback assembly for 32-bit x86 compatibility.

## Important APIs/Data Structures
- Guard macros under test:
  `FERAISEEXCEPT_NOSSE_DIVBYZERO_CHECK`
  `FERAISEEXCEPT_NOSSE_INVALID_CHECK`
- Key conditional:
  `#ifdef __SSE_MATH__ ... #else ... #endif`
- Fallback x87 instructions:
  `fdivp ...; fwait`
  `fdiv ...; fwait`

## Control Flow
1. Under each check macro, the fixture exposes a fixed inline-assembly block.
2. If `__SSE_MATH__` is defined, the original `divss` instruction remains.
3. Otherwise, the fix injects an x87-based fallback sequence.

## Dependencies
- Derived from `inclhack.def` rules `feraiseexcept_nosse_divbyzero` and `feraiseexcept_nosse_invalid`.
- Depends on target/compiler macros such as `__SSE_MATH__`.

## Integration Points
- Serves as regression output for architecture-specific glibc header repairs.
- Demonstrates that `fixincludes` can expand a single problematic line into a conditional multi-line replacement.

## Risks
- Assembly rewrites are target-sensitive and easy to get subtly wrong.
- The fix is specific to a historic glibc/x86 issue; validation coverage can be weak on non-x86 hosts.

## Test/Build Signals
- The two check macros are the direct signals.
- Presence of both SSE and non-SSE branches is the expected transformed output.
- Generated preamble marks the file as a test artifact from `fixincludes`.
