# Research: sources/gcc/gcc/testsuite/c-c++-common/tls-attr-dll.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.
- The file targets thread-local storage model selection under specific ABI and code-generation modes.

## Important APIs/Data Structures
- Locally defined functions: `__declspec`.

## Control Flow
- Local function flow summary: `__declspec`: mostly straight-line expressions/returns. `__declspec`: mostly straight-line expressions/returns.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile { target i?86-*-mingw* x86_64-*-mingw*`; `dg-error "thread-local variable"`; `dg-error "thread-local variable"`.
- Diagnostic text is part of the contract, so compiler wording and location plumbing are integration surfaces: `dg-error "thread-local variable"`; `dg-error "thread-local variable"`.

## Risks
- Diagnostic-matching tests can fail after harmless wording or caret-location changes.

## Test/Build Signals
- Declared test action: `compile`.
