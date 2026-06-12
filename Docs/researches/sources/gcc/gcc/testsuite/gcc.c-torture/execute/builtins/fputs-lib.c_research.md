# Research: sources/gcc/gcc/testsuite/gcc.c-torture/execute/builtins/fputs-lib.c

## Purpose
This file is a support translation unit for the GCC `gcc.c-torture/execute` harness. It supplies helper code that lets companion tests validate builtin folding, fortified wrapper lowering, and libc call substitution without relying on the host libc implementation. The active code path is centered on fputs, fputs_unlocked.

## Important APIs/Data Structures
Defined functions: fputs, fputs_unlocked. Declared external or forward APIs: abort, strlen, fputs. Global state and fixtures: inside_main. Direct textual dependencies via `#include`: <stdio.h>, <stddef.h>.

## Control Flow
This translation unit has no standalone entry point. Control reaches it through exported helper functions or by directly including the file into another listed source. Local call relationships include `fputs_unlocked` -> fputs. Statement mix signals the shape of the scenario: if=2, for=1, return=2.

## Dependencies
It textually depends on <stdio.h>, <stddef.h>. It assumes external symbols such as abort, strlen, fputs are provided by the harness, companion objects, or the C runtime. Runtime behavior also depends on library-style calls to abort, strlen. Shared state is carried through globals including inside_main.

## Integration Points
The file integrates as a helper object for sibling tests, either by being compiled alongside them or by being textually included. Several behaviors are intentionally optimization-sensitive and expect different lowering when `__OPTIMIZE__` is defined.

## Risks
Key risks include the expected result depends on whether GCC folds, inlines, or fortifies builtin calls at the intended optimization stage.

## Test/Build Signals
No explicit `dg-*` directives were found, so the file inherits the default `gcc.c-torture/execute` build-and-run behavior. This is support-only code and is meaningful only when linked or included with a companion execute test. `abort()` is the primary fail signal, so any deviation becomes an immediate runtime failure rather than a logged diagnostic.
