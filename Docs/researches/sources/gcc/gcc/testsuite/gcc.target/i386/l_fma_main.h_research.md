# Research: sources/gcc/gcc/testsuite/gcc.target/i386/l_fma_main.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/l_fma_main.h` is a shared i386 testsuite header that centralizes l fma main helpers, macros, or runtime gating for sibling test files.

## Important APIs/Data Structures
- Defined functions: `compare_result, fma_test`.
- Preprocessor macros: `l_fma_main`.
- File-scope state or operands under test: `m1, m2, m3, m4, test_fails, i, good`.

## Control Flow
This header contributes control flow indirectly. Companion tests include it, then route execution or assembler matching through the helpers and macros it defines.

## Dependencies
Included headers: `<stdio.h>`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages.

## Risks
The main risk is silent drift between source intent and backend behavior if expectations become narrower than the feature under test.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
