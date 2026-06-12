# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/atomic_cmp_exchange_zero_strong_1.c

## Purpose
This regression checks the strong compare-exchange path when the expected value is zero, looking for the right zero-sensitive branch structure rather than redundant setup code.

## Important APIs/Data Structures
Key interfaces are `__atomic_compare_exchange_n`. Important local functions are `foo`. Data objects include file-local scalars and pointers. Locally visible functions: `foo`. Notable builtin/intrinsic calls: `__atomic_compare_exchange_n`.

## Control Flow
Each helper performs exactly one builtin or ACLE operation so the backend pattern remains visible. The file then relies on `dg-final` assembler scans to prove the expected instruction selection, with run-free semantics except where the builtin's return value must stay live.

## Dependencies
Dependencies are the file-local target options in the `dg-*` directives and any included headers: None in this file.. Several tests also depend on LSE being disabled or on a specific architecture revision.

## Integration Points
These files integrate with atomic builtin lowering, compare-exchange expansion, and release-store code generation on AArch64. `atomic_store_with_stshh.c` additionally reaches into the Arm ACLE builtin surface for storage-tagging hints.

## Risks
The tests are tightly coupled to exact instruction sequences and zero-register choices, so backend refactors can fail them even when semantics remain intact. Offset-sensitive store tests are also sensitive to addressing-mode rewrites.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-O2 -march=armv8-a+nolse -mno-outline-atomics" } */`; `/* { dg-skip-if "" { *-*-* } { "-mcpu=*" } { "" } } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-times "cbnz\\tw\[0-9\]+" 2 } } */`.
