# Research: sources/gcc/gcc/testsuite/gcc.dg/Wdangling-pointer-3.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wdangling-pointer` diagnostic behavior using the source pattern encoded in `Wdangling-pointer-3.c`. PR tree-optimization/104715 - false dangling pointer with strstr Vertify that using pointers that have become dangling after they were passed to and returned from strstr is diagnosed. The harness fixes compiler mode with `-Wall`.

## Important APIs/Data Structures
Primary declared or defined functions: `strstr`, `sink`, `nowarn_strstr_static`, `nowarn_strstr_lit`, `warn_strstr_comp_lit`, `warn_strstr_arg`, `warn_strstr_arg_plus_cst`, `warn_strstr_arg_plus_var`. Key source forms: array declarators with qualifiers or VLA forms.

## Control Flow
Control flow is carried by 7 local function definition(s) that execute only enough statements to reach the targeted warning site. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wdangling-pointer` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall. Expected diagnostic counts: `message=4`, `warning=4`. Representative expected text: `unnamed temporary defined here`; `using dangling pointer 't3' to an unnamed temporary`; `'a' declared here`.
