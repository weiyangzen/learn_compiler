# Research: sources/gcc/gcc/testsuite/c-c++-common/spellcheck-missing-option.c

## Purpose
- Provides a testsuite support fragment or compile unit consumed by other listed tests.
- The file targets option or identifier spellchecking diagnostics.

## Important APIs/Data Structures
- Locally defined functions: `test_fopenacc`, `test_fopenmp`.
- Compiler builtins exercised directly: `__builtin_printf`.

## Control Flow
- Local function flow summary: `test_fopenacc`: calls `__builtin_printf`. `test_fopenmp`: calls `__builtin_printf`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-error "'_OPENACC' undeclared" "" { target c`; `dg-error "'_OPENACC' was not declared in this scope" "" { target c++`; `dg-message "'_OPENACC' is defined when using option '-fopenacc'" "" { target *-*-*`; `dg-error "'_OPENMP' undeclared" "" { target c`; `dg-error "'_OPENMP' was not declared in this scope" "" { target c++`; `dg-message "'_OPENMP' is defined when using option '-fopenmp'" "" { target *-*-*`.
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-error "'_OPENACC' undeclared" "" { target c`; `dg-error "'_OPENACC' was not declared in this scope" "" { target c++`; `dg-message "'_OPENACC' is defined when using option '-fopenacc'" "" { target *-*-*`; `dg-error "'_OPENMP' undeclared" "" { target c`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.

## Test/Build Signals
- No explicit `dg-*` expectations are present locally; any signals come from surrounding included tests or harness defaults.
