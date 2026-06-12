# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/abi-call-args-3.c

## Purpose
This compile-only test exercises argument ordering across mixed mask, data, and tuple RVV parameters, including cases where later arguments must be reloaded from memory rather than staying in fixed vector registers.

## Important APIs/Data Structures
The file defines `foo1` through `foo8`, each selecting one incoming argument and storing it to an output pointer. The important data structures are mask types such as `vbool1_t`/`vbool64_t` and grouped data types such as `vint8m4_t`, `vint8m8_t`, and `vint8m1x8_t`.

## Control Flow
Every function is intentionally tiny: it receives a specific mixture of RVV parameters and copies one chosen parameter to memory. The assembly regexes then verify which vector register or reload form GCC used for that parameter position.

## Dependencies
The test depends on `riscv_vector.h` and DejaGnu `check-function-bodies` matching patterns like `vsm.v`, `vs8r.v`, and `vl1re8.v`/`vl8re8.v`.

## Integration Points
This sits at the heart of the RVV calling convention implementation, especially register allocation order when masks and grouped vector arguments compete for the same calling convention space.

## Risks
Bugs here can reorder arguments, assign the wrong grouped register base, or mishandle overflow from register-passed to memory-passed vector arguments.

## Test/Build Signals
mode: compile  options: "-march=rv64gcv_zvfh -mabi=lp64 -O1"  post-compile checks: check-function-bodies "**" ""
