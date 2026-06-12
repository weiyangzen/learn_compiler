# Research: sources/gcc/gcc/testsuite/gcc.dg/Wdouble-promotion.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wdouble-promotion` diagnostic behavior using the source pattern encoded in `Wdouble-promotion.c`. The harness fixes compiler mode with `-std=gnu17 -fpermissive -Wdouble-promotion`.

## Important APIs/Data Structures
Macros: `I`, `ID`. Primary declared or defined functions: `unprototyped_fn`, `varargs_fn`, `double_fn`, `float_fn`, `usual_arithmetic_conversions`, `default_argument_promotion`, `undeclared_fn`, `casts`, `assignments`, `non_evaluated`. Headers: `stddef.h`. Key source forms: complex-number types, variadic declarations or macros.

## Control Flow
Control flow is carried by 5 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-std=gnu17 -fpermissive -Wdouble-promotion`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wdouble-promotion` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -std=gnu17 -fpermissive -Wdouble-promotion. Expected diagnostic counts: `bogus=19`, `warning=14`. Representative expected text: `implicit`; `implicit`; `implicit`.
