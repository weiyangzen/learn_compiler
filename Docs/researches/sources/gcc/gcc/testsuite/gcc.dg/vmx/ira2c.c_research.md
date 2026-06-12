# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/ira2c.c

## Purpose
- Supplies a scalar analog of the `ceil` plus multiply-add pattern used in vector allocator tests.
- The purpose is to keep the same dataflow shape in a non-VMX baseline function.

## Important APIs and Data Structures
- Local helper stubs `__fabs` and `__fmadd` stand in for scalar math operations.
- Function `test(double f32a, double f32b, double f32c)` mirrors the vector pattern by rewriting `f32c` and returning a fused-like multiply-add result.

## Control Flow
- The function first calls `__fabs(f32a)` and then feeds the rewritten value into `__fmadd(f32a, f32b, f32c)`.
- There is no branching or runtime checker; the value of the source is the preserved scalar dataflow shape.

## Dependencies

## Integration Points
- This source integrates with scalar optimizer and register-allocation behavior rather than `<altivec.h>` itself.
- It is best read as a control case for `ira2b.c`, showing the same overall pattern without VMX types.

## Risks
- Because the helpers are trivial and no oracle exists, the file is mainly useful as a compile-time comparison point.
- It does not prove any VMX-specific behavior directly.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- The explicit compile-only directive reflects its role as a baseline code-shape regression.
- GCC testsuite directives mark this translation unit as a compile-only regression.
