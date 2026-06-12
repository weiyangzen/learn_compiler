# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtins/complex-1.c

## Purpose
This file is a self-checking execute regression in GCC's `gcc.c-torture` suite. It exercises builtin folding, fortified wrapper lowering, and libc call substitution by running a narrow scenario and calling `abort()` when generated code deviates from the expected result. The active code path is centered on main_test. The leading comment records extra intent: Test for builtin conj, creal, cimag..

## Important APIs/Data Structures
Defined functions: main_test. Declared external or forward APIs: conjf, conj, conjl, crealf, creal, creall, cimagf, cimag, and 3 more. GCC builtin entry points referenced directly: __builtin_conjf, __builtin_crealf, __builtin_cimagf, __builtin_conj, __builtin_creal, __builtin_cimag, __builtin_conjl, __builtin_creall, and 1 more.

## Control Flow
The file exposes `main_test` rather than its own process entry point. The shared builtins harness in `builtins/lib/main.c` is expected to call it, after which local helper routines execute the actual assertions. Statement mix signals the shape of the scenario: if=36, for=1.

## Dependencies
It assumes external symbols such as conjf, conj, conjl, crealf, creal, creall, cimagf, cimag, and 3 more are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort. GCC-specific compiler support is required for __builtin_conjf, __builtin_crealf, __builtin_cimagf, __builtin_conj, __builtin_creal, __builtin_cimag, __builtin_conjl, __builtin_creall, and 1 more.

## Integration Points
The file integrates with the DejaGNU execute harness by embedding its checks in-process and signaling failure with `abort()`. Its specific hook is the shared builtins driver, which calls `main_test()` from `builtins/lib/main.c`.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage; volatile guards are being used to block constant propagation, so over-aggressive optimization would change the intended signal.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. The file expects the shared builtins driver object to provide `main` and invoke `main_test`. Presence of `link_error` marks an optimizer check: unresolved or called instances would indicate failed folding. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
