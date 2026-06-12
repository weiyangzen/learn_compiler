# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/mov-8.c

## Purpose
RVV mask-move regression covering `vbool64_t` through `vbool1_t`. The file checks that boolean vector object copies are lowered to mask load/store instructions `vlm.v` and `vsm.v` with the expected LMUL setup.

## Important APIs and Data Structures
The important data structures are the mask typedefs from `riscv_vector.h`: `vbool64_t`, `vbool32_t`, `vbool16_t`, `vbool8_t`, `vbool4_t`, `vbool2_t`, and `vbool1_t`. The validation API is the set of DejaGNU body regexes.

## Control Flow
Each `movN` function is a straight-line wrapper that loads a mask object from memory and stores it back to another pointer. The regex comments distinguish the required `vsetvli` parameters for each boolean width and then require one `vlm.v` and one `vsm.v` before return.

## Dependencies
Dependencies include `-march=rv32gcv -mabi=ilp32d -O3`, mask type definitions in `riscv_vector.h`, and DejaGNU's `check-function-bodies` support.

## Integration Points
The file integrates with the RISC-V backend's mask-mode lowering path, which differs from ordinary element-vector moves even though the source-level copy operation looks the same.

## Risks
Mask handling is often special-cased in the backend, so instruction spelling or LMUL setup changes can break this test independently of general vector move coverage. The regexes are intentionally strict about that distinction.

## Test/Build Signals
Success requires compile-time body matches for all seven wrappers, proving that boolean RVV object copies use `vlm.v`/`vsm.v` rather than scalarized or generic vector-move sequences.
