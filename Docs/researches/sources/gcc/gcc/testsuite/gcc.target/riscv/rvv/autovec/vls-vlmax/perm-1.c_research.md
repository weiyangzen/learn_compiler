# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm-1.c

## Purpose
This compile-only test checks that a degenerate shuffle selecting lane `1` everywhere is lowered to immediate `vrgather.vi` operations across a wide set of fixed-length vector types. It is a codegen-focused test rather than a semantic driver.

## Important APIs/Data Structures
The file includes `perm.h` for vector typedefs and uses recursive `MASK_*` macros that expand to repeated `1` indices. `PERMUTE` emits `permute_TYPE` functions using `__builtin_shufflevector`, and `TEST_ALL` instantiates them for 31 signed integer and floating-point vector types.

## Control Flow
Each generated function computes `v = __builtin_shufflevector(values1, values2, mask...)` and stores it through `out`. There is no `main`; the dejagnu postcondition scans the assembler for exactly 31 `vrgather.vi ..., 1` instances.

## Dependencies
It depends on `perm.h`, GCC vector builtins, and RVV compile options `-march=rv64gcv -mabi=lp64d`. The `noipa` attribute is used to stabilize generated function bodies for assembly scanning.

## Integration Points
This file feeds GCC's RVV autovec backend validation by asserting that constant-lane permutation patterns choose the immediate gather form. The paired runtime file `perm_run-1.c` validates the semantic result of the same pattern.

## Risks
The assembler count is intentionally brittle with respect to backend strategy changes; benign lowering changes could fail the test. It only covers the repeated lane-1 pattern, so other constant indices are validated elsewhere.

## Test/Build Signals
`dg-do compile` makes this a compile-phase regression. The critical signal is `scan-assembler-times` expecting 31 `vrgather.vi` instructions with immediate `1`.
