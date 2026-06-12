# Research: sources/gcc/gcc/testsuite/gcc.target/i386/m128-check.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/m128-check.h` is a shared i386 testsuite header that centralizes m128 check helpers, macros, or runtime gating for sibling test files.

## Important APIs/Data Structures
- Preprocessor macros: `ARRAY_SIZE, PRINTF, CHECK_EXP, ESP_FLOAT, ESP_DOUBLE, CHECK_ARRAY, CHECK_FP_ARRAY, CHECK_FP_EXP`.
- Named data structures or aliases: `x, union ieee754_float, union ieee754_double`.
- File-scope state or operands under test: `x, a, i, err, d`.
- GCC attributes that shape semantics: `noinline, unused, packed`.

## Control Flow
This header contributes control flow indirectly. Companion tests include it, then route execution or assembler matching through the helpers and macros it defines.

## Dependencies
Included headers: `<stdio.h>, <xmmintrin.h>, <emmintrin.h>`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages.

## Risks
Attribute-heavy cases depend on both frontend parsing and the backend honoring those attributes consistently.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
