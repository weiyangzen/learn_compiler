# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/atomic-op-imm.c

## Purpose
This file checks immediate-form atomic arithmetic and logical builtins on a global `int`, making sure the constant `4096` is preserved as an immediate in all generated sequences.

## Important APIs/Data Structures
Key interfaces are `atomic_fetch_add_RELAXED`; `__atomic_fetch_add`; `atomic_fetch_sub_ACQUIRE`; `__atomic_fetch_sub`; `atomic_fetch_add_negative_RELAXED`; `atomic_fetch_sub_negative_ACQUIRE`; `atomic_fetch_and_SEQ_CST`; `__atomic_fetch_and`; `atomic_fetch_nand_ACQ_REL`; `__atomic_fetch_nand`; `atomic_fetch_xor_CONSUME`; `__atomic_fetch_xor`; `atomic_fetch_or_RELAXED`; `__atomic_fetch_or`; `atomic_add_fetch_ACQUIRE`; `__atomic_add_fetch`; `atomic_sub_fetch_RELAXED`; `__atomic_sub_fetch`; `atomic_and_fetch_SEQ_CST`; `__atomic_and_fetch`; `atomic_nand_fetch_ACQUIRE`; `__atomic_nand_fetch`; `atomic_xor_fetch_RELEASE`; `__atomic_xor_fetch`; `atomic_or_fetch_CONSUME`; `__atomic_or_fetch`. Important local functions are `atomic_fetch_add_RELAXED`; `atomic_fetch_sub_ACQUIRE`; `atomic_fetch_add_negative_RELAXED`; `atomic_fetch_sub_negative_ACQUIRE`; `atomic_fetch_and_SEQ_CST`; `atomic_fetch_nand_ACQ_REL`; `atomic_fetch_xor_CONSUME`; `atomic_fetch_or_RELAXED`; `atomic_add_fetch_ACQUIRE`; `atomic_sub_fetch_RELAXED`; `atomic_and_fetch_SEQ_CST`; `atomic_nand_fetch_ACQUIRE`; `atomic_xor_fetch_RELEASE`; `atomic_or_fetch_CONSUME`. Data objects include v. Locally visible functions: `atomic_fetch_add_RELAXED`; `atomic_fetch_sub_ACQUIRE`; `atomic_fetch_add_negative_RELAXED`; `atomic_fetch_sub_negative_ACQUIRE`; `atomic_fetch_and_SEQ_CST`; `atomic_fetch_nand_ACQ_REL`; `atomic_fetch_xor_CONSUME`; `atomic_fetch_or_RELAXED`; `atomic_add_fetch_ACQUIRE`; `atomic_sub_fetch_RELAXED`; `atomic_and_fetch_SEQ_CST`; `atomic_nand_fetch_ACQUIRE`. Notable builtin/intrinsic calls: `atomic_fetch_add_RELAXED`; `__atomic_fetch_add`; `atomic_fetch_sub_ACQUIRE`; `__atomic_fetch_sub`; `atomic_fetch_add_negative_RELAXED`; `atomic_fetch_sub_negative_ACQUIRE`; `atomic_fetch_and_SEQ_CST`; `__atomic_fetch_and`; `atomic_fetch_nand_ACQ_REL`; `__atomic_fetch_nand`.

## Control Flow
Each helper performs exactly one builtin or ACLE operation so the backend pattern remains visible. The file then relies on `dg-final` assembler scans to prove the expected instruction selection, with run-free semantics except where the builtin's return value must stay live.

## Dependencies
Dependencies are the file-local target options in the `dg-*` directives and any included headers: None in this file.. Several tests also depend on LSE being disabled or on a specific architecture revision.

## Integration Points
These files integrate with atomic builtin lowering, compare-exchange expansion, and release-store code generation on AArch64. `atomic_store_with_stshh.c` additionally reaches into the Arm ACLE builtin surface for storage-tagging hints.

## Risks
The tests are tightly coupled to exact instruction sequences and zero-register choices, so backend refactors can fail them even when semantics remain intact. Offset-sensitive store tests are also sensitive to addressing-mode rewrites.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-march=armv8-a+nolse -O2 -mno-outline-atomics" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-times "\tw\[0-9\]+, w\[0-9\]+, #*4096" 14 } } */`.
