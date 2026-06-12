# Research: sources/gcc/gcc/testsuite/gcc.dg/Wbuiltin-declaration-mismatch-7.c

## Purpose
This `gcc.dg` compile-focused testcase probes GCC's `Wbuiltin-declaration-mismatch` diagnostic behavior using the source pattern encoded in `Wbuiltin-declaration-mismatch-7.c`. PR c/86125 - missing -Wbuiltin-declaration-mismatch on a mismatched return type Verify that a declaration of vfprintf() with withe the wrong last argument triggers -Wbuiltin-declaration-mismatch even without -Wextra. The harness fixes compiler mode with `-Wbuiltin-declaration-mismatch`.

## Important APIs/Data Structures
Typedefs: `size_t`. Named data structures/types: `StdioFile`. Primary declared or defined functions: `fprintf`, `vfprintf`, `fputc`, `fputs`, `fscanf`, `vfscanf`, `fwrite`. Key source forms: variadic declarations or macros, aggregate types.

## Control Flow
There is no runtime-oriented body logic; the test is driven mostly by declarations and prototypes whose shape alone should trigger or suppress diagnostics. Inline `dg-warning`, `dg-error`, `dg-message`, and `dg-note` markers pin expected diagnostics to the precise declaration, statement, or expression being exercised.

## Dependencies
The file depends on the DejaGnu `gcc.dg` harness and its `dg-*` directives for compile-only validation. Primary option dependency: `-Wbuiltin-declaration-mismatch`.

## Integration Points
The testcase integrates with GCC's parser, semantic analysis, and diagnostic formatting pipeline by feeding it constructs meant to hit the `Wbuiltin-declaration-mismatch` path.

## Risks
The report target is sensitive to exact diagnostic text, option defaults, and source line association, so small wording or front-end refactors can invalidate the test without changing the underlying language rule.

## Test/Build Signals
`dg-do`: compile. `dg-options`: -Wbuiltin-declaration-mismatch. Expected diagnostic counts: `warning=7`. Representative expected text: `conflicting types for built-in function .fprintf.; expected .int\\\(\[a-z_\]+ \\\*, const char \\\*, \.\.\.\\\).`; `conflicting types for built-in function .vfprintf.; expected .int\\\(\[a-z_\]+ \\\*, const char \\\*, \[^\n\r,\\\)\]+\\\).`; `conflicting types for built-in function .fputc.; expected .int\\\(int,  void \\\*\\\).`.
