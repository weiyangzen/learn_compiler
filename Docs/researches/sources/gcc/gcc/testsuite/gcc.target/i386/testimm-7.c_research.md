# Research: sources/gcc/gcc/testsuite/gcc.target/i386/testimm-7.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/testimm-7.c` is a focused GCC testsuite regression for `gcc.target/i386`. It isolates one optimizer, ABI, or instruction-selection corner case so changes in the x86 frontend/middle-end/backend pipeline show up as a targeted test failure.

## Important APIs/Data Structures
- Defined functions: `test2bit, test2args`.
- Target-facing builtins/intrinsics under test: `_mm_permute2_pd, _mm256_permute2_pd, _mm_permute2_ps, _mm256_permute2_ps, _mm_extracti_si64, _mm_inserti_si64`.
- File-scope state or operands under test: `i4, a4, d4, l4, b4, e4, m4, k4, f4`.

## Control Flow
The file is structured around one or more small helpers that isolate a single backend or optimizer corner. That narrow control flow keeps the final assembly or dump evidence stable enough for DejaGnu matcher-based regression checking.

## Dependencies
- Direct compile options: `"-O0 -mxop"`.
- Effective-target guards: `xop`.
- Headers used to expose target APIs or harness helpers: `x86intrin.h`.

## Integration Points
Its integration surface is the normal GCC path from frontend IR construction through optimization into x86 backend emission, with DejaGnu scans acting as the external contract for success.

## Risks
- Because the source is intentionally minimal, small optimizer changes can flip the exact textual evidence even when user-visible behavior stays correct.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-options`: `"-O0 -mxop"`.
- Effective-target requirements: `xop`.
- `dg-final` and related checks: 0 parsed directives; 0 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 expected diagnostics; 0 bogus-diagnostic guards.
