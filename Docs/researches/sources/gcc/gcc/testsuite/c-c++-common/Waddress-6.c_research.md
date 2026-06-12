# Research: sources/gcc/gcc/testsuite/c-c++-common/Waddress-6.c

## Purpose
This test verifies that `-Waddress` is suppressed for expressions originating entirely from macro expansion when desired, but still fires when the warning-worthy comparison occurs outside the macro body.

## Important APIs/data structures
- Macro `F(x)` expands to `((&x) != 0)` and is used to assert a no-warning case.
- Macro `G(x, i)` expands to `((&x) + i)` and is used in a comparison outside the macro to assert a warning case.
- Redefining `malloc` as `__builtin_malloc` creates an object-like macro case where the address warning should still appear.
- Functions `warn_nomacro`, `nowarn_macro_expansion`, `warn_function_macro_expansion`, and `warn_object_macro_expansion` each target one diagnostic scenario.

## Control flow
Each function returns a single expression. The interesting control decision is in GCC's diagnostic machinery: code expanded from `F` should not warn, while `G(*p, i) != 0` and `malloc != 0` should warn because the problematic comparison is attributable to user code outside or beyond the macro body.

## Dependencies
The file depends on GCC source-location tracking through macro expansion and on `-Waddress` warning emission policy. No runtime or library dependencies exist.

## Integration points
This test protects user experience rather than language semantics: it ensures GCC points warnings at user-written comparisons instead of noisy macro internals, while still diagnosing suspicious post-expansion expressions.

## Risks
Macro location tracking is subtle. Refactoring diagnostic logic or source-range handling can easily produce over-warning inside macros or under-warning outside them, so this file is a guard against both regressions.

## Test/build signals
The compile-only signal is that `warn_nomacro`, `warn_function_macro_expansion`, and `warn_object_macro_expansion` emit warnings as annotated, while `nowarn_macro_expansion` stays quiet.
