# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/cpymem-strategy-3.c

## Purpose
This file is part of the stringop-strategy coverage for RVV-enabled `memcpy` expansion. It pairs a specific `-mstringop-strategy` option with a shared helper so the testsuite can verify whether GCC chooses vector code or a libc call under that policy.

## Important APIs/data structures
The file is small and relies more on DejaGnu directives than on a large local API surface.

## Control flow
Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated.

## Dependencies
Headers: `"cpymem-strategy.h"`. Build options pin the target configuration to `-march=rv32gcv -mabi=ilp32d -mstringop-strategy=vector`. The DejaGnu action is `compile`. This file depends on the local helper header to supply the shared copy scenarios while varying only command-line strategy flags.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. These files also touch GCC middle-end builtin expansion for string operations, so changes in generic builtin lowering can break them even when RVV instruction patterns stay unchanged.

## Risks
These tests are sensitive to heuristics such as length thresholds, LMUL selection, alignment assumptions, and libcall-vs-inline policy, so backend or middle-end tuning can change the expected sequence.

## Test/build signals
Mode: `compile`. Command-line options: `-march=rv32gcv -mabi=ilp32d -mstringop-strategy=vector`. Final checks: `scan-assembler-times v[ls]+e[0-9]+\.v\tv[0-9]+\,0\([a-z0-9]+\) 4 target no-opts "-mrvv-vector-bits=zvl"`, `scan-assembler-times v[ls]+e[0-9]+\.v\tv[0-9]+\,0\([a-z0-9]+\) 2 target any-opts "-mrvv-vector-bits=zvl"`. Assembler/tree expectations mention `v[ls]+e[0-9]+\.v\tv[0-9]+\,0\([a-z0-9]+\)`.
