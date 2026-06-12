# Research: sources/gcc/gcc/testsuite/gcc.target/i386/invariant-ternlog-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/invariant-ternlog-2.c` is an intrinsic or SIMD codegen test for invariant ternlog 2. It focuses on whether GCC maps builtin/vector operations onto the intended x86 instruction forms.

## Important APIs/Data Structures
- Defined functions: `f`.
- x86 intrinsic surface: `_mm512_ternarylogic_epi64`.

## Control Flow
The file is organized as isolated helper routines (`f`). Each routine encodes one operand shape or backend corner case, and 1 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Included headers: `<immintrin.h>`. Direct compile options: `"-mavx512f -O2"`.

## Integration Points
The file integrates `<immintrin.h>` or sibling vector headers with x86 builtin expansion and final instruction selection in the backend. Its assertions are delivered through `dg-final` assembly scans, so instruction selection and textual emission both matter.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mavx512f -O2"`.
- `dg-final` checks: 2 parsed directives, including 1 raw scans, 1 counted scans, 0 negative scans, and 0 function-body regex checks.
- Representative matcher tokens: `vmovdqa, vpternlog.*zmm0.*zmm0.*zmm0`.
