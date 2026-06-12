# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-math-4.c

## Purpose
Extends scalar builtin folding coverage to functionality that depended on newer MPFR support, especially Bessel functions, `remquo`/`remainder`/`drem`, and reentrant `lgamma_r`/`gamma_r`.

## Important APIs/Data Structures
`TESTIT`, `TESTIT_R`, `TESTIT2`, and `TESTIT2_R` cover one- and two-argument builtins. `TESTIT2_REMQUO` validates both the floating remainder and the integer quotient bits from `remquo`, while `TESTIT_LGAMMA_REENT` and `TESTIT_LGAMMA_REENT_R` check return value plus signgam output for reentrant gamma-family builtins.

## Control Flow
`main` executes the full matrix: `j0`, `j1`, `jn`, `y0`, `y1`, `yn`, many `remquo` sign/quotient cases, wraparound behavior near `INT_MAX`, and `lgamma_r`/`gamma_r` with signgam checks. Some sections are guarded by `__OPTIMIZE__` because they rely on propagated locals such as the quotient variable `q`.

## Dependencies
The file depends on builtin Bessel and gamma spellings, `__builtin_copysign*`, target mantissa-size macros, and the unresolved `link_error` oracle.

## Integration Points
This regression pushes further into libm-adjacent builtins that are more complex than the usual trig/exponential set. It checks not only folded return values but also secondary outputs passed by pointer.

## Risks
`remquo` and gamma reentrant variants are easy to miscompile because they combine numeric results with side-channel outputs. The quotient wraparound tests are also type-width-sensitive and guarded by mantissa-size conditions.

## Test/Build Signals
`dg-do link` remains the top-level harness mode, but the file is effectively an executable oracle expressed through conditional `link_error` calls. Optimization is required for parts of the pointer-output validation.
