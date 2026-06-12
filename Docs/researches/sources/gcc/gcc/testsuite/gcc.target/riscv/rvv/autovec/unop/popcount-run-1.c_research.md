# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/popcount-run-1.c

## Purpose
- This is a run-time correctness test for the RVV popcount vectorization path. It reuses the loop bodies from `popcount-1.c` and validates scalar results for 32-bit and 64-bit inputs.

## Important APIs/Data Structures
- The named loop entry points are intentionally marked `noipa`, keeping them available as concrete vectorization targets in the generated assembly and dumps.

## Control Flow
- There is no executable `main`; the file’s observable behavior is entirely through DejaGnu directives and the macro-expanded function body emitted during compilation.

## Dependencies
- Direct include dependencies: `popcount-1.c`.
- It also relies on named DejaGnu option bundles via `dg-add-options`: `riscv_v`.

## Integration Points
- Integration is explicit and textual: the file includes `popcount-1.c` directly so that the same loop bodies used for compile-time vectorization checks are executed in a run-time harness.

## Risks
- Several expectations are encoded as literal saturation sentinels such as `0x11111100`, `0xe0e0f0f0`, `0x9900aab3`, `0x00040003`; if GCC or the target runtime changes how out-of-range, NaN, or infinity conversions are represented, this test will fail even when the change is intentional.
- These tests are tightly coupled to successful auto-vectorization. Small changes in loop form, target feature gating, or dump wording can break the checks without changing popcount semantics.
- Empty inline assembly memory barriers are used to keep loads visible to the optimizer before the vectorized popcount routines run.

## Test/Build Signals
