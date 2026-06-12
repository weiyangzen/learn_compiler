# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtins/complex-1-lib.c

## Purpose
This file is a support translation unit for the GCC `gcc.c-torture/execute` harness. It supplies helper code that lets companion tests validate builtin folding, fortified wrapper lowering, and libc call substitution without relying on the host libc implementation. The active code path is centered on conjf, conj, conjl, crealf, creal, creall, cimagf, cimag, and 1 more.

## Important APIs/Data Structures
Defined functions: conjf, conj, conjl, crealf, creal, creall, cimagf, cimag, and 1 more. Declared external or forward APIs: abort. Macros shaping the test surface: ABORT_INSIDE_MAIN. Global state and fixtures: inside_main.

## Control Flow
This translation unit has no standalone entry point. Control reaches it through exported helper functions or by directly including the file into another listed source. Statement mix signals the shape of the scenario: if=1, else=1, while=2, return=9.

## Dependencies
It assumes external symbols such as abort are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort. Shared state is carried through globals including inside_main.

## Integration Points
The file integrates as a helper object for sibling tests, either by being compiled alongside them or by being textually included. Several behaviors are intentionally optimization-sensitive and expect different lowering when `__OPTIMIZE__` is defined.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. This is support-only code and is meaningful only when linked or included with a companion execute test. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
