# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/shift-1.c

## Purpose
This file tests vector-vector arithmetic right shift autovectorization for signed integer types. It generates 46 fixed-length cases across `int8_t`, `int16_t`, `int32_t`, and `int64_t` widths and checks that the backend emits `vsra.vv` without touching CSRs.

## Important APIs/Data Structures
- `DEF_OP_VV(shift, n, type, >>)` is the operative macro, instantiated for widths 1..4096 (`int8_t`), 1..2048 (`int16_t`), 1..1024 (`int32_t`), and 1..512 (`int64_t`).
- The generated functions likely consume two vectors and apply lane-wise signed right shift.
- DejaGnu directives require `vsra.vv` 35 times and forbid `csrr`.

## Control Flow
The handwritten source only declares macro expansions. The generated code is expected to be straight-line lane-wise shifts, and the testsuite observes their assembly rather than executing them.

## Dependencies
This file depends on `def.h`, RVV target support, disabled scheduling passes, and `-mrvv-max-lmul=m8`. The disabled schedulers are significant because the test is code-shape sensitive.

## Integration Points
It exercises GCC's lowering of signed vector right shifts to RVV vector-vector instructions. The count mismatch between 46 instantiations and 35 required `vsra.vv` occurrences suggests some cases may fold or lower differently, which is part of the backend contract being tracked.

## Risks
Because the scan count is lower than the number of generated functions, this test is especially sensitive to details hidden in `def.h` or in per-width lowering heuristics. Any backend change that introduces alternative but correct instruction forms can break the scan.

## Test/Build Signals
The file passes only if assembly contains exactly 35 `vsra.vv` instructions and no `csrr`. There is no runtime oracle in the source itself.
