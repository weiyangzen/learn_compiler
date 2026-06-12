# Research: sources/gcc/gcc/testsuite/gcc.dg/Wattributes-8.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wattributes` diagnostic behavior using the source pattern encoded in `Wattributes-8.c`. PR middle-end/84108 - incorrect -Wattributes warning for packed/aligned conflict on struct members The harness fixes compiler mode with `-Wall -Wattributes`.

## Important APIs/Data Structures
Macros: `ATTR`, `ASSERT`. Primary declared or defined functions: `ASSERT`. Key source forms: attribute annotations, aggregate types.

## Control Flow
There is no runtime-oriented body logic; the test is driven mostly by declarations and prototypes whose shape alone should trigger or suppress diagnostics. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall -Wattributes`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wattributes` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall -Wattributes. Expected diagnostic counts: `bogus=2`, `warning=2`. Representative expected text: `\\\[-Wattributes`; `attribute ignored`; `\\\[-Wattributes`.
