# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/atomic_store_with_stshh.c

## Purpose
This file exercises the Arm ACLE builtin `__atomic_store_with_stshh` across many source and destination types, memory orders, and streaming/keep hints, then matches the exact store shapes in assembly.

## Important APIs/Data Structures
Key interfaces are `__atomic_store_with_stshh`. Important local functions are `testFun1`; `testFun2`; `testFun3`; `testFun4`; `testFun5`; `testFun6`; `testFun7`; `testFun8`; `testFun9`; `testFun10`; `testFun11`. Data objects include file-local scalars and pointers. Headers/templates referenced: `<arm_acle.h>`. Locally visible functions: `testFun1`; `testFun2`; `testFun3`; `testFun4`; `testFun5`; `testFun6`; `testFun7`; `testFun8`; `testFun9`; `testFun10`; `testFun11`. Notable builtin/intrinsic calls: `__atomic_store_with_stshh`.

## Control Flow
Each helper performs exactly one builtin or ACLE operation so the backend pattern remains visible. The file then relies on `dg-final` assembler scans to prove the expected instruction selection, with run-free semantics except where the builtin's return value must stay live.

## Dependencies
Dependencies are the file-local target options in the `dg-*` directives and any included headers: <arm_acle.h>. Several tests also depend on LSE being disabled or on a specific architecture revision.

## Integration Points
These files integrate with atomic builtin lowering, compare-exchange expansion, and release-store code generation on AArch64. `atomic_store_with_stshh.c` additionally reaches into the Arm ACLE builtin surface for storage-tagging hints.

## Risks
The tests are tightly coupled to exact instruction sequences and zero-register choices, so backend refactors can fail them even when semantics remain intact. Offset-sensitive store tests are also sensitive to addressing-mode rewrites.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-O2 -march=armv8-a -save-temps" } */`. Assembler/dump checks: `/* { dg-final { check-function-bodies "**" "" } } */`.
