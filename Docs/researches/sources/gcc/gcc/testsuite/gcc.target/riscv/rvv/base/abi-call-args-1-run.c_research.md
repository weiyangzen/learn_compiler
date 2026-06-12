# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-args-1-run.c

## Purpose
This runtime companion validates that the argument-passing rules exercised in `abi-call-args-1.c` preserve mask bits and vector payload data all the way through a real call boundary.

## Important APIs/Data Structures
Key helpers are `check_mask`, `check_data`, `INIT_DATA`, `FOO_MASK`, and `FOO_DATA`. The test also uses `__riscv_vsetvlmax_e8m8` and `__riscv_vsetvlmax_e8mf8` to size golden buffers for the various LMUL/mask density cases.

## Control Flow
The `main` routine computes a baseline VL, synthesizes golden buffers, reinterprets them as many RVV types, calls the imported `foo_<type>` wrappers, and aborts on the first mismatch. Mask comparisons use packed-bit tail handling; data comparisons walk each element linearly.

## Dependencies
The file depends on `abi-call-args-1.c` via `dg-additional-sources`, standard C runtime headers for memory and failure handling, and `riscv_vector.h` for the concrete vector types and VL queries.

## Integration Points
This is the end-to-end ABI check for the register assignments that the compile-only file inspects. It ties frontend type lowering, call sequence generation, callee stores, and caller-side reinterpretation together.

## Risks
A backend bug can pass compile-time assembler regexes yet still corrupt packed masks, tuple grouping, or LMUL-sized payload lengths at runtime. This file is the semantic backstop against that class of bug.

## Test/Build Signals
options: "-O1"  extra directives: abi-call-args-1.c 
