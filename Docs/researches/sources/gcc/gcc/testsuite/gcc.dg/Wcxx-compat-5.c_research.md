# Research: sources/gcc/gcc/testsuite/gcc.dg/Wcxx-compat-5.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wcxx-compat` diagnostic behavior using the source pattern encoded in `Wcxx-compat-5.c`. The harness fixes compiler mode with `-Wc++-compat`.

## Important APIs/Data Structures
Named data structures/types: `s`, `E1`, `E2`. Primary declared or defined functions: `f1`, `f2`. Key source forms: enumeration types, aggregate types, branching constructs that affect definite initialization or fallthrough analysis.

## Control Flow
Control flow is carried by 3 local function definition(s) that execute only enough statements to reach the targeted warning site. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wc++-compat`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wcxx-compat` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wc++-compat. Expected diagnostic counts: `warning=6`. Representative expected text: `invalid in C\[+\]\[+\]`; `invalid in C\[+\]\[+\]`; `invalid in C\[+\]\[+\]`.
