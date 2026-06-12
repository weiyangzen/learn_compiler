# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-version-1.c

## Purpose
This is a minimal conformance test for the predefined macro `__STDC_VERSION__` in C99 mode. It verifies that compiling with `-std=c99 -pedantic-errors` exposes the C99-required value `199901L`.

## Important APIs/data structures
- DejaGnu directives:
  - `dg-do compile`
  - `dg-options "-std=c99 -pedantic-errors"`
- Preprocessor check:
  - `#if __STDC_VERSION__ == 199901L`
  - `#error "Bad __STDC_VERSION__."`
- Sentinel declaration:
  - `int i;` exists only so the translation unit is non-empty on the success path.

## Control flow
The file’s behavior is entirely preprocessor-driven:
1. The compiler enters C99 mode.
2. The preprocessor evaluates `__STDC_VERSION__`.
3. If the value is exactly `199901L`, compilation continues and `int i;` is parsed.
4. Otherwise, preprocessing emits `#error`, causing the compile test to fail.

## Dependencies
- GCC’s predefined macro logic for C standard selection.
- DejaGnu compile-test harness.
- `-std=c99` mode rather than the longer `iso9899:1999` spelling used in neighboring tests.

## Integration points
- Validates a user-visible contract between command-line standard selection and preprocessor-visible feature macros.
- Serves as a sanity check that front-end dialect configuration and preprocessor state are synchronized.

## Risks
- Very narrow coverage: it checks one exact macro value in one language mode and does not test GNU dialects, later C standards, or absence of the macro in pre-C99 modes.
- Because it is a compile-only preprocessor test, it does not catch downstream misbehavior if the macro is right but other C99 features are misconfigured.

## Test/build signals
- Pass signal: compile succeeds with no `#error`.
- Failure signal: `Bad __STDC_VERSION__.` indicates GCC reported the wrong version macro for `-std=c99`.
- The file is intentionally tiny, so any failure here points directly at standard-mode macro setup rather than parser complexity.
