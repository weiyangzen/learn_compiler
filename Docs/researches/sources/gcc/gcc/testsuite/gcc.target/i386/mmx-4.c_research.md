# Research: sources/gcc/gcc/testsuite/gcc.target/i386/mmx-4.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/mmx-4.c` is an intrinsic or SIMD codegen test for mmx 4. It focuses on whether GCC maps builtin/vector operations onto the intended x86 instruction forms.

## Important APIs/Data Structures
- Defined functions: `mmx_test, mmx_tests, dump64_16, dump64_32, dump64_64, check`.
- x86 intrinsic surface: `_mm_srai_pi16, _mm_sra_pi16, _mm_srai_pi32, _mm_sra_pi32, _mm_srli_pi16, _mm_srl_pi16, _mm_srli_pi32, _mm_srl_pi32, _mm_srli_si64, _mm_srl_si64, and 6 more`.
- Preprocessor macros: `SHIFT`.
- Named data structures or aliases: `v`.
- File-scope state or operands under test: `v, c, s, t, u, buf, comparison, reference_mmx, i, p, p_input, p_comparison, and 1 more`.
- GCC attributes that shape semantics: `noinline`.

## Control Flow
The executable path enters `mmx_test` and drives a short scenario-specific harness. It also relies on included helper code. Most runtime checks reduce to straight-line comparisons followed by `abort`, `exit`, or silent success.

## Dependencies
Included headers: `"mmx-check.h", <mmintrin.h>, <string.h>`. Direct compile options: `"-O2 -mmmx"`.

## Integration Points
The file integrates `<immintrin.h>` or sibling vector headers with x86 builtin expansion and final instruction selection in the backend. It also composes with local testsuite helpers such as `"mmx-check.h"`.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes. Attribute-heavy cases depend on both frontend parsing and the backend honoring those attributes consistently.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2 -mmmx"`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
