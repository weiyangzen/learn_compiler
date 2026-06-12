# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbuiltin-declaration-mismatch-8.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbuiltin-declaration-mismatch` diagnostic behavior using the source pattern encoded in `Wbuiltin-declaration-mismatch-8.c`. PR c/86125 - missing -Wbuiltin-declaration-mismatch on a mismatched return type Verify that declarations of file I/O built-ins with different definitions of struct FILE triggers -Wbuiltin-declaration-mismatch when -Wextra is specified. The harness fixes compiler mode with `-Wall -Wbuiltin-declaration-mismatch`.

## Important APIs/Data Structures
Typedefs: `AlsoFooFile`, `FooFilePtr`. Named data structures/types: `FooFile`, `BarFile`. Primary declared or defined functions: `fputc`, `fprintf`, `fscanf`, `vfprintf`, `fputs`. GCC/library built-ins under test: `__builtin_va_list`. Key source forms: variadic declarations or macros, aggregate types, pragma-based diagnostic state changes.

## Control Flow
There is no runtime-oriented body logic; the test is driven mostly by declarations and prototypes whose shape alone should trigger or suppress diagnostics. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall -Wbuiltin-declaration-mismatch`. Semantic coverage also depends on GCC recognizing the referenced built-ins and folding their special diagnostics correctly.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbuiltin-declaration-mismatch` path. It also exercises pragma-driven warning state transitions, so pragma handling and warning classification are part of the integration surface. Built-in declaration matching or call checking is also relevant because the testcase relies on GCC-specific knowledge of library intrinsics.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wall -Wbuiltin-declaration-mismatch. Expected diagnostic counts: `warning=1`. Representative expected text: `mismatch in argument 2 type of built-in function .fputs.; expected .struct FooFile \\\*.`.
