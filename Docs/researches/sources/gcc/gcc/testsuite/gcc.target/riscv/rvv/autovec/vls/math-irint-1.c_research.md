# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/math-irint-1.c

## Purpose
This file is the double-precision variant of the integer round-to-nearest test. It validates lowering of `__builtin_irint` from `double` vectors to `int` vectors using RVV narrowing conversion instructions.

## Important APIs/Data Structures
The file uses `DEF_OP_V_CVT` from `def.h` with source `double`, destination `int`, and builtin `__builtin_irint`. Ten width variants are instantiated through macro expansion.

## Control Flow
No explicit code path exists in the file body. The compile-only test runs with `-ffast-math -fdump-tree-optimized`, then requires nine `vfncvt.x.f.w` matches, rejects `csrr`, and rejects the duplicated-width strings in the optimized dump.

## Dependencies
Visible dependencies are `def.h`, DejaGnu directives, and the RV64GCV target including `zvfh` in the file's `dg-options`. The critical dependency is the backend path that lowers double-to-int rounding through RVV narrowing conversion.

## Integration Points
This test integrates double-precision builtin handling with fixed-length RVV conversion selection. It complements the float variant and helps detect regressions specific to wide floating-point lane lowering.

## Risks
The exact opcode count can fail if an additional width vectorizes or if the backend changes the conversion strategy for only part of the width set. The optimized-dump absence checks can also be invalidated by textual formatting changes.

## Test/Build Signals
The file passes when it compiles successfully, emits no `csrr`, emits none of the forbidden width-string fragments in the optimized dump, and emits `vfncvt.x.f.w` exactly nine times.
