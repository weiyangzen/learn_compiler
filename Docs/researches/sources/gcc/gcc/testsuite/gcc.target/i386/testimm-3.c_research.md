# Research: sources/gcc/gcc/testsuite/gcc.target/i386/testimm-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/testimm-3.c` is a frontend and builtin-diagnostics regression that feeds intentionally invalid immediates or operand forms into x86 intrinsics so GCC emits the required compile-time errors instead of silently accepting out-of-range constants.

## Important APIs/Data Structures
- Defined functions: `test8bit, test5bit, test4bit, test2bit, test1bit`.
- Target-facing builtins/intrinsics under test: `_mm_cmpistrm, _mm_cmpistri, _mm_cmpistra, _mm_cmpistrc, _mm_cmpistro, _mm_cmpistrs, _mm_cmpistrz, _mm_cmpestrm, _mm_cmpestri, _mm_cmpestra, _mm_cmpestrc, _mm_cmpestro`.
- File-scope state or operands under test: `i4, a4, d4, l4, b4, e4, m4, k4, f4`.

## Control Flow
The control flow is intentionally trivial because the real contract is semantic checking during parsing and builtin expansion. Each helper function makes one or more intrinsic calls with illegal immediates so the compiler must reject them at compile time with the expected diagnostic text.

## Dependencies
- Direct compile options: `"-O0 -mf16c -maes -mpclmul"`.
- Headers used to expose target APIs or harness helpers: `x86intrin.h`.

## Integration Points
The integration point is between x86 intrinsic headers, builtin argument validation, and diagnostic emission. The backend should never see a valid expansion path for the out-of-range immediates; the frontend or builtin layer must stop compilation with the exact targeted error.

## Risks
- Diagnostic tests are sensitive to wording changes. A valid improvement to error text can still require coordinated updates to the matcher strings.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O0 -mf16c -maes -mpclmul"`.
- `dg-final` and related checks: 0 parsed directives; 0 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 54 expected diagnostics; 0 bogus-diagnostic guards.
