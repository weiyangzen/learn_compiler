# Research: sources/gcc/gcc/testsuite/gcc.dg/fma-6.c

## Purpose
Checks GCC tree folding for fused-multiply-add patterns in `fma-6`, ensuring the expected internal FMA form appears in dumps when target support exists.

## Important APIs/Data Structures
- Builtins: __builtin_fma, __builtin_fmaf
- Top-level functions: f1, f2, f3, f4, f5, f6, f7, f8, f9, f10

## Control Flow
Each function exposes one algebraic FMA shape. The test has no runtime execution; success is determined by whether the selected tree dump contains the expected internal fused operation count.

## Dependencies
- Depends on GCC dump infrastructure for pass(es): optimized.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- Its main consumer is GCC dump verification for pass(es) optimized, so changes in pass naming or dump formatting can affect it even if code generation stays correct.

## Risks
- Dump-based matching is structurally brittle; legitimate optimizer refactors can change spelling or pass timing without changing semantics.
- Builtin-specific expectations can fail if GCC changes canonical internal builtins or lowers the operation earlier or later than this test assumes.

## Test/Build Signals
- Options/feature gates: /* { dg-options "-O2 -fdump-tree-optimized" } */
- Post-build signals: /* { dg-final { scan-tree-dump-times { = \.FNMA \(} 14 "optimized" { target { scalar_all_fma && { ! loongarch*-*-* } } } } } */
