# Research: sources/gcc/gcc/testsuite/gcc.dg/Wint-conversion-2.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wint-conversion` diagnostic behavior using the source pattern encoded in `Wint-conversion-2.c`. PR middle-end/86202 - ICE in get_range_info calling an invalid memcpy() declaration The harness fixes compiler mode with `-fpermissive -Wint-conversion`.

## Important APIs/Data Structures
Primary declared or defined functions: `f`, `memcpy`. Key source forms: memory built-in call patterns.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-fpermissive -Wint-conversion`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wint-conversion` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -fpermissive -Wint-conversion. Expected diagnostic counts: `warning=2`. Representative expected text: `conflicting types for built-in function .memcpy.`; `passing argument`.
