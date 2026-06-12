# Research: sources/gcc/gcc/testsuite/gcc.target/i386/intrinsics_opt-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/intrinsics_opt-2.c` is an intrinsic or SIMD codegen test for intrinsics opt 2. It focuses on whether GCC maps builtin/vector operations onto the intended x86 instruction forms.

## Important APIs/Data Structures
- Defined functions: `f`.
- x86 intrinsic surface: `_mm_sub_pd, _mm_mul_pd, _mm_storeh_pd`.
- GCC builtins used directly: `__builtin_constant_p`.
- File-scope state or operands under test: `r, z`.

## Control Flow
The file is organized as isolated helper routines (`f`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Included headers: `<emmintrin.h>`. Direct compile options: `"-O -ffast-math -msse2 -fdump-tree-optimized"`.

## Integration Points
The file integrates `<immintrin.h>` or sibling vector headers with x86 builtin expansion and final instruction selection in the backend.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O -ffast-math -msse2 -fdump-tree-optimized"`.
- `dg-final` checks: 1 parsed directives, including 0 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
