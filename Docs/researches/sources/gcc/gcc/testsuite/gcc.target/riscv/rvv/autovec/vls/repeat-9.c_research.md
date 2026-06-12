# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/repeat-9.c

## Purpose
This source tests alternating repeated-lane construction for `float` fixed-length RVV vectors. It instantiates `DEF_REPEAT` for nine widths, from `v4sf` through `v1024sf`, and asserts a move-based lowering that avoids floating slide-down insertion.

## Important APIs/Data Structures
- `DEF_REPEAT(...)` is used 9 times with alternating `var0` and `var1` lane arguments.
- The `sf` vector aliases indicate single-precision floating-point elements.
- DejaGnu directives define a compile-only RVV test with exact assembler constraints.

## Control Flow
There is no handwritten control flow in the file. The macros likely expand to straight-line constructors or assignment functions, and the test harness validates the assembly after compilation.

## Dependencies
The file depends on `def.h` for all concrete vector/helper definitions and on the RISC-V RVV backend with the same ISA and optimization settings used across the VLS tests.

## Integration Points
It integrates with GCC's floating fixed-length vector lowering path, particularly the code that decides whether a repeated scalar pattern can be synthesized without slide operations. DejaGnu provides the enforcement mechanism.

## Risks
As with nearby repeat tests, the exact instruction count is a brittle contract. The file also cannot independently verify the helper-generated source shape because `def.h` is outside the permitted file list.

## Test/Build Signals
The file expects exactly 9 `vmv.v.x` instructions and explicitly forbids `vfslide1down.vf`. Those checks are the sole build-time signal that the intended lowering occurred.
