# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512bw-vpackusdw-2.c

## Purpose
This file is a runtime regression test that computes a scalar reference result and aborts if the AVX-512BW lowering changes lane values or mask semantics. The test is driven by `CALC` and sibling helper functions.

## Important APIs/Data Structures
- Harness vector/union abstractions: `i_d`, `i_w`.
- Mask types/macros in play: `MASK_TYPE`.
- Defined functions: `CALC`, `TEST`.

## Control Flow
- The testsuite entrypoint initializes inputs, invokes the intrinsic under test, then compares the produced lanes or mask bits against an expected result before calling `abort` on mismatch.
- `CALC` acts as the scalar oracle, typically iterating lane-by-lane to reconstruct merge, zero-mask, saturation, or byte-alignment semantics.
- The implementation uses 3 loops, has 5 conditional branches.

## Dependencies
- `avx512f-helper.h` for the testsuite harness, union helpers, `TEST` entrypoint wiring, and `abort`-based validation
- `avx512f-mask-type.h` for lane-count-specific mask typedefs and merge/zero helper macros
- `<limits.h>` for saturation bounds such as `SHRT_MIN` and `SHRT_MAX`

## Integration Points
- Target gating ties the file to DejaGnu effective-target checks: `avx512bw`.
- Compiler integration depends on the requested options: `-O2 -mavx512bw`.
- Successful integration requires the generated binary to run under the requested ISA, not just to assemble, because observable lane values are checked at runtime.

## Risks
- The main risk is silent semantic drift: lane ordering, saturation, merge-mask handling, or zero-mask handling could change while still producing valid-looking vector code.

## Test/Build Signals
- Primary mode: `run`.
- Build flags: `-O2 -mavx512bw`.
- Effective-target requirements: `avx512bw`.
- Runtime success signal: the generated executable exits normally; any semantic mismatch triggers `abort()`.
