# Research: sources/gcc/gcc/testsuite/gcc.target/csky/fpuv3/fpv3_fftoi_rm.c

## Purpose
This target-specific compile test drives __builtin_lfloorf, __builtin_lfloor, __builtin_floorf, __builtin_floor, and 4 more through the frontend and backend so emitted code, lowering choices, or operand constraints stay stable.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_lfloorf, __builtin_lfloor, __builtin_floorf, __builtin_floor, __builtin_lceilf, __builtin_lceil, __builtin_ceilf, __builtin_ceil`.
- Defined functions/entry points: `lfloor_float32, lfloor_float64, floor_float32, floor_float64, lceil_float32, lceil_float64, ceil_float32, ceil_float64`.
- Harness mode: `compile` with options `"-ffast-math"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler=8).

## Control Flow
The compiler mainly needs to lower `lfloor_float32, lfloor_float64, floor_float32, floor_float64, lceil_float32, lceil_float64, and 2 more`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `csky` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_lfloorf, __builtin_lfloor, __builtin_floorf, __builtin_floor, __builtin_lceilf, and 3 more.

## Integration Points
The case integrates with the C-SKY backend, cpu/fpu option parsing, and dg-final scans that lock in backend instruction selection.

## Risks
C-SKY cases are sensitive to selected core/FPU features, hard-vs-soft float ABI, and exact opcode naming in assembly output. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-ffast-math"`. Pass/fail is partly determined by dg-final assembler scans.
