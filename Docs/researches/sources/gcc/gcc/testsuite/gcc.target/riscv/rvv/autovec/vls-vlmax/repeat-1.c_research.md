# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/repeat-1.c

## Purpose
This compile-only test checks code generation for building alternating two-byte repetition patterns from scalar arguments. It spans byte vectors from 2 to 128 bytes on RV32GCV.

## Important APIs/Data Structures
The file defines `vnx2qi` through `vnx128qi` and seven `f_vnx*qi` functions. Each function constructs a vector literal alternating scalar inputs `a` and `b` and stores it through an `int8_t *out` pointer.

## Control Flow
Each function is straight-line: construct a vector constant from repeated scalars and store it. Assembly scans then look for a specific strategy mix: seven `vmv.v.x`, six `slli`, six `or`, and one `vslide1down.vx`.

## Dependencies
The file depends on `<stdint-gcc.h>`, GCC vector literals, and RV32GCV compilation with `-mabi=ilp32d`. `noipa` is used to keep function bodies intact for inspection.

## Integration Points
This source is the compile-time half of the first repetition test pair, with `repeat_run-1.c` validating semantics. It specifically probes whether scalar-packing and lane-insertion idioms are recognized efficiently for alternating byte patterns.

## Risks
Instruction-count expectations are fragile because different scalar-pack strategies could still be correct. Only byte vectors are covered here, and the pattern is fixed to a two-element alternation.

## Test/Build Signals
The build passes when the exact assembler counts for `vmv.v.x`, `slli`, `or`, and `vslide1down.vx` are met. There is no runtime execution in this file.
