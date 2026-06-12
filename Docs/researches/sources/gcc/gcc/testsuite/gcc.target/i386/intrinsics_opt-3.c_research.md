# Research: sources/gcc/gcc/testsuite/gcc.target/i386/intrinsics_opt-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/intrinsics_opt-3.c` is an intrinsic or SIMD codegen test for intrinsics opt 3. It focuses on whether GCC maps builtin/vector operations onto the intended x86 instruction forms.

## Important APIs/Data Structures
- Defined functions: `f`.
- x86 intrinsic surface: `_mm_set1_pd, _mm_storeh_pd`.
- File-scope state or operands under test: `x, r`.

## Control Flow
The file is organized as isolated helper routines (`f`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Included headers: `<emmintrin.h>`. Direct compile options: `"-O -msse2"`.

## Integration Points
The file integrates `<immintrin.h>` or sibling vector headers with x86 builtin expansion and final instruction selection in the backend. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Negative assembly scans can break because of harmless aliases, renamed symbols, or equivalent instruction spellings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O -msse2"`.
- `dg-final` checks: 1 parsed directives, including 0 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `unpckhpd`.
