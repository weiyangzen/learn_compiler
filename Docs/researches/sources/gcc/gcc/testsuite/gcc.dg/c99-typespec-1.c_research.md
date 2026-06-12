# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-typespec-1.c

## Purpose
This GCC testsuite input stress-tests C99 type-specifier parsing under `-std=iso9899:1999 -pedantic-errors`. It enumerates a large matrix of declaration spellings and uses DejaGnu expectations to assert which combinations must compile and which must be rejected. The file exists to guard the C front end's rules for legal specifier combinations, especially around `_Bool`, `_Complex`, typedef names, signedness, and multi-keyword integer forms.

## Important APIs/data structures
- DejaGnu directives:
  - `/* { dg-do compile } */` declares a compile-only test.
  - `/* { dg-options "-std=iso9899:1999 -pedantic-errors" } */` fixes the language mode.
  - `/* { dg-error ... } */` marks declarations that must trigger diagnostics.
- Test declarations:
  - `typedef char type;` introduces a typedef name used as a competing type specifier.
  - Global pointer declarations `... *xN;` encode individual test cases; the declarator body is irrelevant, only the specifier sequence matters.
- Implicit data model:
  - The file is effectively a hand-expanded table of valid and invalid specifier tuples. There are 1,055 `dg-error` annotations, so most rows are negative cases.

## Control flow
There is no runtime control flow. The test operates entirely during parsing and semantic analysis:
1. GCC parses each global declaration in order.
2. For valid combinations, the declaration must be accepted silently.
3. For invalid combinations, GCC must emit an error matching the attached `dg-error`.
4. The harness compares actual diagnostics against the embedded expectations.

The file’s structure starts with single-keyword cases, then expands through pairs and longer sequences such as `short int`, `long double`, `unsigned long long int`, and invalid mixtures involving typedef names or duplicate/incompatible specifiers. Because every case is isolated as a separate declaration, one parser regression can be localized to a specific specifier combination.

## Dependencies
- GCC C front-end parsing and semantic checks for C99 declaration specifiers.
- DejaGnu `dg-*` comment processing in the GCC testsuite harness.
- The selected dialect flag `-std=iso9899:1999 -pedantic-errors`, which turns standard violations into hard errors.

## Integration points
- Integrates with GCC’s `gcc.dg` testsuite bucket, so it runs as part of C front-end regression coverage.
- Exercises compatibility between lexer/parser handling of keywords and semantic normalization of declaration specifier lists.
- Uses typedef-name resolution (`type`) to verify that typedef names cannot be freely mixed with builtin type specifiers.

## Risks
- The file is generated-style and very long (1,164 lines), so manual edits can easily misalign an expectation with the intended declaration.
- Diagnostic matching is intentionally loose in many places (`dg-error ""`) and checks mostly for presence, not exact wording; this protects against wording churn but can miss degraded diagnostic quality.
- Coverage is broad for specifier combinations but narrow in context: all cases are global pointer declarations, so it does not validate contextual interactions like attributes, storage classes, or declarators with more structure.
- `_Complex` coverage is historically sensitive because the header comment notes expected standards evolution; future standard-mode handling changes could invalidate assumptions if the test is reused outside strict C99 mode.

## Test/build signals
- Compile-only signal: pass means GCC accepts legal C99 type-specifier combinations and rejects illegal ones under pedantic mode.
- Failure signal: unexpected acceptance, missing errors, or extra diagnostics on any `xN` declaration.
- Useful indicators from the source itself:
  - 1,055 negative expectations via `dg-error`.
  - Positive anchor cases include `char`, `short int`, `long double`, `signed char`, `unsigned long`, `_Complex float`, and related canonical forms.
