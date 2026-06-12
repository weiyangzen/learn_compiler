# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/atomic-op-long.c

## Purpose
This file checks non-LSE atomic operations on `long` values and expects classic `ldxr`/`stxr` loops rather than LSE instructions.

## Important APIs/Data Structures
Key interfaces are `atomic_fetch_add_RELAXED`; `__atomic_fetch_add`; `atomic_fetch_sub_RELAXED`; `__atomic_fetch_sub`; `atomic_fetch_and_RELAXED`; `__atomic_fetch_and`; `atomic_fetch_nand_RELAXED`; `__atomic_fetch_nand`; `atomic_fetch_xor_RELAXED`; `__atomic_fetch_xor`; `atomic_fetch_or_RELAXED`; `__atomic_fetch_or`. Important local functions are `atomic_fetch_add_RELAXED`; `atomic_fetch_sub_RELAXED`; `atomic_fetch_and_RELAXED`; `atomic_fetch_nand_RELAXED`; `atomic_fetch_xor_RELAXED`; `atomic_fetch_or_RELAXED`. Data objects include v. Locally visible functions: `atomic_fetch_add_RELAXED`; `atomic_fetch_sub_RELAXED`; `atomic_fetch_and_RELAXED`; `atomic_fetch_nand_RELAXED`; `atomic_fetch_xor_RELAXED`; `atomic_fetch_or_RELAXED`. Notable builtin/intrinsic calls: `atomic_fetch_add_RELAXED`; `__atomic_fetch_add`; `atomic_fetch_sub_RELAXED`; `__atomic_fetch_sub`; `atomic_fetch_and_RELAXED`; `__atomic_fetch_and`; `atomic_fetch_nand_RELAXED`; `__atomic_fetch_nand`; `atomic_fetch_xor_RELAXED`; `__atomic_fetch_xor`.

## Control Flow
Each helper performs exactly one builtin or ACLE operation so the backend pattern remains visible. The file then relies on `dg-final` assembler scans to prove the expected instruction selection, with run-free semantics except where the builtin's return value must stay live.

## Dependencies
Dependencies are the file-local target options in the `dg-*` directives and any included headers: None in this file.. Several tests also depend on LSE being disabled or on a specific architecture revision.

## Integration Points
These files integrate with atomic builtin lowering, compare-exchange expansion, and release-store code generation on AArch64. `atomic_store_with_stshh.c` additionally reaches into the Arm ACLE builtin surface for storage-tagging hints.

## Risks
The tests are tightly coupled to exact instruction sequences and zero-register choices, so backend refactors can fail them even when semantics remain intact. Offset-sensitive store tests are also sensitive to addressing-mode rewrites.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-march=armv8-a+nolse -O2 -mno-outline-atomics" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-times "ldxr\tx\[0-9\]+, \\\[x\[0-9\]+\\\]" 6 {target lp64} } } */`; `/* { dg-final { scan-assembler-times "ldxr\tw\[0-9\]+, \\\[x\[0-9\]+\\\]" 6 {target ilp32} } } */`; `/* { dg-final { scan-assembler-times "stxr\tw\[0-9\]+, x\[0-9\]+, \\\[x\[0-9\]+\\\]" 6 {target lp64} } } */`; `/* { dg-final { scan-assembler-times "stxr\tw\[0-9\]+, w\[0-9\]+, \\\[x\[0-9\]+\\\]" 6 {target ilp32} } } */`.
