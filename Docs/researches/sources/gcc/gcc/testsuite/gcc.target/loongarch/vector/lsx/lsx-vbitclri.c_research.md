# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vbitclri.c

## Purpose
This file validates the immediate-position bit-clear intrinsics. Instead of sourcing bit indexes from another vector, each operation clears a fixed bit within every byte, halfword, word, or doubleword lane.

## Important APIs and Data Structures
- `__lsx_vbitclri_b`
- `__lsx_vbitclri_h`
- `__lsx_vbitclri_w`
- `__lsx_vbitclri_d`
- `__m128i` vectors store lane data.
- `ASSERTEQ_64` validates the final vector.

## Control Flow
The program is a linear set of immediate-driven cases. Each case loads one input vector, applies a chosen immediate bit index, and compares the output with a constant expected vector. The test intentionally spans many immediates, including low bits, high lane-local bits, and positions that should leave the input unchanged because the targeted bit is already clear.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGNU compile directive: `-mlsx -w -fno-strict-aliasing`

## Integration Points
This file plugs into the LoongArch LSX intrinsic tests and checks that immediate encoding, per-lane bit numbering, and lane width selection are all handled correctly by GCC.

## Risks
- Immediate semantics are difficult to read directly from the hex results, especially for halfword and word variants.
- The file does not test invalid immediates; it assumes the frontend enforces legal constants.
- The generated style includes many nearly trivial zero cases, which increase bulk more than explanation.

## Test/Build Signals
- LSX-enabled compilation is mandatory.
- Runtime assertion success proves correctness.
- Failures would likely indicate immediate mis-encoding, wrong lane width, or off-by-one bit numbering.
