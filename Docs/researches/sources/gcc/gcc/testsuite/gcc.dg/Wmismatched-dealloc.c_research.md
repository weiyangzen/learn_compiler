# Research: sources/gcc/gcc/testsuite/gcc.dg/Wmismatched-dealloc.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wmismatched-dealloc` diagnostic behavior using the source pattern encoded in `Wmismatched-dealloc.c`. PR middle-end/94527 - Add an attribute that marks a function as freeing an object Verify that attribute malloc with one or two arguments has the expected effect on diagnostics. The harness fixes compiler mode with `-Wall -ftrack-macro-expansion=0`.

## Important APIs/Data Structures
Macros: `A`. Typedefs: `FILE`, `size_t`. Named data structures/types: `FILE`. Primary declared or defined functions: `free`, `malloc`, `realloc`, `fclose`, `fdopen`, `fopen`, `fmemopen`, `freopen`, `tmpfile`, `open_memstream`, `open_wmemstream`, `pclose`. Key source forms: attribute annotations, variadic declarations or macros, aggregate types, array indexing or declarators.

## Control Flow
Control flow is carried by 10 local function definition(s) that execute only enough statements to reach the targeted warning site. Any branching or loop syntax is present only to put the compiler into the right semantic context for the warning, not to model application behavior. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wall -ftrack-macro-expansion=0`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wmismatched-dealloc` path. Attribute merging and redeclaration compatibility logic are part of the integration path for this source.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-options`: -Wall -ftrack-macro-expansion=0. Expected diagnostic counts: `message=19`, `warning=22`. Representative expected text: `returned from 'fdopen'`; `'release' called on pointer returned from a mismatched allocation function`; `returned from 'fdopen'`.
