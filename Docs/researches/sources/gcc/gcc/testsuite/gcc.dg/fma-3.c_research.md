# Research: sources/gcc/gcc/testsuite/gcc.dg/fma-3.c

## Purpose
Checks GCC tree folding for fused-multiply-add patterns in `fma-3`, ensuring the expected internal FMA form appears in dumps when target support exists.

## Important APIs/Data Structures
- Top-level functions: f1, f2

## Control Flow
Each function exposes one algebraic FMA shape. The test has no runtime execution; success is determined by whether the selected tree dump contains the expected internal fused operation count.

## Dependencies
- Depends on GCC dump infrastructure for pass(es): widening_mul.

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.
- Its main consumer is GCC dump verification for pass(es) widening_mul, so changes in pass naming or dump formatting can affect it even if code generation stays correct.

## Risks
- Dump-based matching is structurally brittle; legitimate optimizer refactors can change spelling or pass timing without changing semantics.

## Test/Build Signals
- Options/feature gates: /* { dg-options "-O2 -fdump-tree-widening_mul" } */
- Post-build signals: /* { dg-final { scan-tree-dump-times { = \.FNMA \(} 2 "widening_mul" { target { scalar_all_fma && { ! loongarch*-*-* } } } } } */
