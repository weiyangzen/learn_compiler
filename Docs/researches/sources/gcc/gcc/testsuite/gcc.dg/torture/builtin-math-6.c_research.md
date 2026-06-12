# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-math-6.c

## Purpose
Validates constant folding of complex math builtins with constant arguments, covering both exact symmetries and approximate expected values for transcendental functions.

## Important APIs/Data Structures
The file builds a macro DSL around sign checks (`CKSGN_*`, `COMPLEX_CKSGN_*`), exact-result checks (`TESTIT_COMPLEX`, `TESTIT_COMPLEX2`), and approximate 1% envelope checks (`TESTIT_COMPLEX_R`, `TESTIT_COMPLEX_R2`, `TESTIT_COMPLEX_R2_ISZ`). Higher-level `*_ALLNEG` macros enumerate combinations of conjugation and sign flips.

## Control Flow
`main` executes the entire matrix directly. It checks unary complex functions such as `cacos`, `casin`, `ccos`, `clog`, and `csqrt`, then binary `cpow` cases ranging from exact integer-exponent identities to approximate complex exponentiation with nontrivial operands.

## Dependencies
The file depends on complex math builtins, conjugation/copy-sign helpers, and the unresolved two-argument `link_error` sink used to report both line number and case index.

## Integration Points
This is the positive-folding counterpart to `builtin-math-5.c`. It ensures GCC’s complex builtin folder is wired to the right MPC operations and preserves sign conventions for real and imaginary parts.

## Risks
Approximate checks deliberately allow 1% error, so they detect gross miswiring rather than ulp-scale inaccuracies. Signed-zero behavior is still checked exactly, and the special `ISZ` variant exists because MPC changed how zero-imaginary signs were handled across releases.

## Test/Build Signals
`dg-do link` means the link succeeds only if all conditions are folded enough to avoid unresolved `link_error` calls. The per-case value number in `link_error` makes failures easier to localize in dump output.
