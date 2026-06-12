# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvexth-2.c

## Purpose
This file validates the unsigned high-half widening extraction family: `__lasx_xvexth_hu_bu`, `__lasx_xvexth_wu_hu`, `__lasx_xvexth_du_wu`, and `__lasx_xvexth_qu_du`. Its role is to confirm upper-half lane selection with zero-extension semantics.

## Important APIs/Data Structures
- `__lasx_xvexth_hu_bu`: byte to halfword unsigned high-half widening.
- `__lasx_xvexth_wu_hu`: halfword to word unsigned high-half widening.
- `__lasx_xvexth_du_wu`: word to doubleword unsigned high-half widening.
- `__lasx_xvexth_qu_du`: doubleword to quadword unsigned high-half widening.
- `__m256i` vectors and `ASSERTEQ_64` are the core runtime structures.

## Control Flow
- `main` is a long straight-line list of independent cases.
- The first third of the file concentrates on byte-source zero-extension, then halfword-source widening, then word-source widening, and finally `qu/du` cases.
- Inputs include zeros, all-ones patterns, `0x7fff`/`0xffff` style boundaries, and mixed packed values that reveal whether upper bits are cleared in widened results.
- Each case uses direct 64-bit chunk stores, invokes one intrinsic, and verifies the exact 256-bit result.

## Dependencies
- GCC test configuration via `-mlasx -w -fno-strict-aliasing`.
- `<lasxintrin.h>` for LASX intrinsics.
- `../simd_correctness_check.h` for `ASSERTEQ_64`.

## Integration Points
- Complements `lasx-xvexth-1.c` by covering the unsigned half of the `xvexth` family.
- Exercises wide-lane handling up through `qu/du`, which is useful for catching backend mistakes in zero-extension across large element widths.
- Uses the standard GCC runtime test shape, so it plugs directly into existing testsuite infrastructure.

## Risks
- The source is mechanically structured and lightly documented, so the intended lane mapping must be inferred from intrinsic names and expected values.
- Coverage is extensive for hand-picked values but still finite; it cannot prove the full state space of upper-half extraction semantics.
- As with neighboring files, aliasing-based initialization is tolerated via `-fno-strict-aliasing` rather than by using a safer construction pattern.

## Test/Build Signals
- `-mlasx` is the decisive build signal.
- Success is defined by all `ASSERTEQ_64` checks passing and `main` returning `0`.
- Expected outputs dominated by `0x0000...` high parts make the zero-extension contract visible across the file.
