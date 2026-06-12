# Research: sources/gcc/gcc/testsuite/c-c++-common/Waddress-4.c

## Purpose
This regression test extends `-Waddress` coverage to pointer arithmetic on arrays, ordinary pointers, and pointers-to-arrays, including known folding cases that are still expected to fail.

## Important APIs/data structures
- `intptr_t` and `uintptr_t` typedefs support the cast-suppression checks.
- External arrays `ax` and `a2` plus functions `T`, `test_ax_plus_eq_0`, `test_a2_plus_eq_0`, `test_p_plus_eq_0`, and `test_pa_plus_eq_0` generate the diagnostic cases.
- Several `dg-warning` annotations include `{ xfail *-*-* }` markers for known unresolved cases labeled `pr102555`.

## Control flow
Each function feeds pointer-arithmetic expressions to `T(...)`. The test expects warnings for expressions that remain non-null after arithmetic such as `ax + 0 == 0` or `&(*p)[i] == 0`, while documenting exceptions where folding currently rewrites the expression too early to warn.

## Dependencies
The file depends on GCC frontend folding, pointer semantics, and DejaGnu's support for expected-failure annotations. No standard headers are required.

## Integration points
It complements `Waddress-3.c` by moving from raw array identities to derived pointer expressions and macro-equivalent forms like `&p[0]`. The expected-failure markers make it both a regression test and a living record of known diagnostic gaps.

## Risks
Because many expressions are semantically similar but fold differently, small frontend changes can flip diagnostics unexpectedly. The `xfail` cases are especially fragile because fixing the bug requires updating the test expectations.

## Test/build signals
The build signal is diagnostic matching: ordinary annotated warnings must appear, suppressions must remain quiet, and `xfail` warnings are treated as known not-yet-met expectations rather than hard failures.
