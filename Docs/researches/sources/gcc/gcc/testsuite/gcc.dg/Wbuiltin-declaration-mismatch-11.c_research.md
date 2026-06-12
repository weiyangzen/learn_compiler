# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbuiltin-declaration-mismatch-11.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbuiltin-declaration-mismatch` diagnostic behavior using the source pattern encoded in `Wbuiltin-declaration-mismatch-11.c`. PR c/86125 The harness fixes compiler mode with `-Wbuiltin-declaration-mismatch -Wextra -Wno-ignored-qualifiers`.

## Important APIs/Data Structures
Typedefs: `size_t`, `FILE`, `fenv_t`, `fexcept_t`, `cint`. Named data structures/types: `FILE`, `tm`, `fenv_t`, `fexcept_t`. Primary declared or defined functions: `strftime`, `fprintf`, `putc`, `fegetenv`, `fesetenv`, `fegetexceptflag`, `fesetexceptflag`. Key source forms: attribute annotations, variadic declarations or macros, aggregate types.

## Control Flow
There is no runtime-oriented body logic; the test is driven mostly by declarations and prototypes whose shape alone should trigger or suppress diagnostics. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wbuiltin-declaration-mismatch -Wextra -Wno-ignored-qualifiers`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbuiltin-declaration-mismatch` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wbuiltin-declaration-mismatch -Wextra -Wno-ignored-qualifiers. Expected diagnostic counts: `bogus=7`. Representative expected text: `mismatch in argument 1 type of built-in function`; `mismatch in argument 2 type of built-in function`; `mismatch in return type of built-in function`.
