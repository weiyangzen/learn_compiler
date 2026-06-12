# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-cproj-2.c

## Purpose
Checks the simpler `-ffinite-math-only` case for `cproj`: when infinities and NaNs are assumed absent, every `cproj` call should fold to its argument expression directly.

## Important APIs/Data Structures
`CPROJ`, `CPROJF`, and `CPROJL` wrap the builtin spellings. `TEST_EXPRS` compares each projected value with the original expression for long double, double, and float complex inputs.

## Control Flow
`foo` runs `TEST_EXPRS` on the incoming complex variables and on simple derived expressions such as doubling and squaring. Under `__OPTIMIZE__`, all checks should fold away, leaving no `link_error` reference for the link step.

## Dependencies
The file depends on `-ffinite-math-only`, optimization, unresolved `link_error`, and the complex `cproj` builtins.

## Integration Points
It is a targeted constant-folder regression for the finite-math assumption. Compared with `builtin-cproj-1.c`, this one focuses on the rule simplification enabled by the option rather than the detailed special-value semantics.

## Risks
Because it assumes no infinities or NaNs, the test’s validity is tied to the exact optimizer contract of `-ffinite-math-only`. If that contract changes, the oracle may need to shift with it.

## Test/Build Signals
`dg-do link` and `-ffinite-math-only` make this a pure optimization test. The link succeeds only when `link_error` is fully optimized away.
