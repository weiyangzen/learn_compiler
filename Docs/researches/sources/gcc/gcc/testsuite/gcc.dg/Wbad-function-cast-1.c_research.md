# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbad-function-cast-1.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbad-function-cast` diagnostic behavior using the source pattern encoded in `Wbad-function-cast-1.c`. Test operation of -Wbad-function-cast.  Bug 6980 complained of the wording of the diagnostic. Origin: Joseph Myers <jsm@polyomino.org.uk> The harness fixes compiler mode with `-Wbad-function-cast`.

## Important APIs/Data Structures
Named data structures/types: `e`, `f`. Primary declared or defined functions: `vf`, `if1`, `if2`, `if3`, `rf1`, `rf2`, `cf`, `bf`, `foo`. Key source forms: complex-number types, boolean scalar types, enumeration types.

## Control Flow
Control flow is carried by 1 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wbad-function-cast`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbad-function-cast` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wbad-function-cast. Expected diagnostic counts: `warning=10`. Representative expected text: `cast from function call of type 'int' to non-matching type 'float'`; `cast from function call of type 'char' to non-matching type 'double'`; `cast from function call of type 'long int' to non-matching type '_Bool'`.
