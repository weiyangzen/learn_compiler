# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/ior-2.c

## Purpose
This file checks autovectorized bitwise OR where one operand is the immediate value `-16`. The purpose is to verify that GCC recognizes the constant form and selects RVV vector-immediate OR rather than falling back to vector-vector lowering.

## Important APIs/Data Structures
It uses `DEF_OP_VI_M16` from `def.h`, again with the operator token `|`, over `int8_t`, `int16_t`, `int32_t`, and `int64_t`. The width coverage mirrors `ior-1.c`, but the macro name and final scan show the generated operations are immediate-based.

## Control Flow
The file contains no handwritten algorithmic flow. DejaGnu compiles it with RV64GCV plus scheduling disabled, then requires `vor.vi` with immediate `-16` exactly 42 times and no `csrr`.

## Dependencies
The visible dependencies are `def.h`, DejaGnu, the RVV backend, and the same scheduler-stabilizing flags used by the vector-vector test. Those flags are important because this file is asserting an exact textual immediate form in assembly.

## Integration Points
This test integrates with constant-propagation and instruction-selection logic that distinguishes vector-immediate OR from vector-vector OR. It specifically exercises the immediate encoding boundary at a negative literal that should stay representable in `vor.vi`.

## Risks
The test is sensitive both to autovectorization decisions and to immediate-lowering rules. If GCC begins materializing `-16` in a register for some widths, or if schedule differences perturb the emitted text unexpectedly, the file will fail even with correct semantics.

## Test/Build Signals
Passing output is a successful compile plus exactly 42 occurrences of `vor.vi ... -16` and no `csrr` instructions in the resulting assembly.
