# Research: sources/gcc/fixincludes/tests/base/bits/string2.h

## Purpose
This fixture captures expected output for two glibc string-header fixes: `glibc_c99_inline_3` and `glibc_strncpy`. It verifies both inline-policy correction and replacement of a warning-prone `strncpy` macro body with a builtin call.

## Important APIs/Data Structures
- Guard macros under test:
  `GLIBC_C99_INLINE_3_CHECK`
  `GLIBC_STRNCPY_CHECK`
- Key transformed definitions:
  `__STRING_INLINE` gated on `__cplusplus || __GNUC_STDC_INLINE__`
  `#define strncpy(dest, src, n) __builtin_strncpy (...)`

## Control Flow
1. `GLIBC_C99_INLINE_3_CHECK` exposes the fixed inline policy branch.
2. `GLIBC_STRNCPY_CHECK` exposes the simplified builtin-based `strncpy` macro.
3. The two transformations are independent and gated separately.

## Dependencies
- Derived from `inclhack.def` rules `glibc_c99_inline_3` and `glibc_strncpy`.
- Depends on GCC inline semantics and builtin function support.

## Integration Points
- Acts as regression output for glibc header cleanup in C and C++ modes.
- Demonstrates that multiple unrelated fixes can land in the same expected-output header.

## Risks
- Inline semantics differ across GCC versions and language modes, so this area is version-sensitive.
- Replacing macro bodies with builtins is safe only if the rule matches the intended broken form.

## Test/Build Signals
- The two check macros are the direct regression switches.
- The `__GNUC_STDC_INLINE__` condition and builtin `strncpy` call are the expected-output signatures.
- Generated preamble confirms fixture status.
