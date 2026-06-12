# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/repeat-8.c

## Purpose
This file extends the repeat-pattern regression to `_Float16` fixed-length RVV vectors. It covers 10 widths, from `v4hf` through `v2048hf`, and checks that GCC avoids `vfslide1down.vf` when building alternating half-precision lane patterns.

## Important APIs/Data Structures
- `DEF_REPEAT(...)` is instantiated 10 times for half-precision vector types.
- The `hf` aliases denote vectors of `_Float16` elements.
- The bottom-of-file DejaGnu directives check for `vmv.v.x` usage and forbid floating slide-down insertion.

## Control Flow
The test source is macro-driven and contains no handwritten loops or branches. Each generated function is expected to be straight-line code whose only observable contract here is the resulting assembly pattern.

## Dependencies
It depends on `def.h` for type aliases, macro bodies, and scalar placeholders, and on a target with both RVV and ZVFH enabled. Optimization and LMUL settings mirror the integer repeat tests.

## Integration Points
The file probes GCC's interaction between fixed-length vector construction and RVV floating-point lane setup for half precision. It also depends on DejaGnu's instruction scanning to encode the regression.

## Risks
This test can fail on benign backend changes that preserve semantics but choose different floating/vector setup sequences. Because helper macros were not inspected, the exact emitted C form is inferred from the invocation list and the negative slide check.

## Test/Build Signals
The expected code shape is exactly 10 `vmv.v.x` instructions and no `vfslide1down.vf`. The negative scan is the distinguishing signal relative to the integer repeat files.
