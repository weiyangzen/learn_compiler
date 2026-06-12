# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/atomic-store.c

## Purpose
This file validates how `atomic_store` and `atomic_store_explicit` lower across element sizes, offsets, and architecture levels, especially the choice between scaled, unscaled, and release-store forms.

## Important APIs/Data Structures
Key interfaces are `atomic_store_explicit`; `atomic_store`. Important local functions are `foo_toolarge_offset`; `foo_negative`; `foo_older_arch`; `target`. Data objects include int8_t; int16_t; int32_t; int64_t. Headers/templates referenced: `<stdatomic.h>`. Locally visible functions: `foo_toolarge_offset`; `foo_negative`; `foo_older_arch`; `target`. Important local types: `typedef __INT8_TYPE__ int8_t;`; `typedef __INT16_TYPE__ int16_t;`; `typedef __INT32_TYPE__ int32_t;`; `typedef __INT64_TYPE__ int64_t;`. Key macros: `STORE_TESTS`. Notable builtin/intrinsic calls: `atomic_store_explicit`; `atomic_store`.

## Control Flow
Each helper performs exactly one builtin or ACLE operation so the backend pattern remains visible. The file then relies on `dg-final` assembler scans to prove the expected instruction selection, with run-free semantics except where the builtin's return value must stay live.

## Dependencies
Dependencies are the file-local target options in the `dg-*` directives and any included headers: <stdatomic.h>. Several tests also depend on LSE being disabled or on a specific architecture revision. Target features are also adjusted locally with `#pragma GCC target`.

## Integration Points
These files integrate with atomic builtin lowering, compare-exchange expansion, and release-store code generation on AArch64. `atomic_store_with_stshh.c` additionally reaches into the Arm ACLE builtin surface for storage-tagging hints.

## Risks
The tests are tightly coupled to exact instruction sequences and zero-register choices, so backend refactors can fail them even when semantics remain intact. Offset-sensitive store tests are also sensitive to addressing-mode rewrites.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-march=armv8.4-a -O2" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-times "strb\tw\[0-9\]+, \\\[x\[0-9\]+\\\]" 1 } } */`; `/* { dg-final { scan-assembler-times "stlrb\tw\[0-9\]+, \\\[x\[0-9\]+\\\]" 1 { target { ! ilp32 } } } } */`; `/* { dg-final { scan-assembler-times "stlrb\tw\[0-9\]+, \\\[x\[0-9\]+\\\]" 2 { target { ilp32 } } } } */`; `/* { dg-final { scan-assembler-times "stlurb\tw\[0-9\]+, \\\[x\[0-9\]+, 1\\\]" 1 } } */`; `/* { dg-final { scan-assembler-times "stlurb\tw\[0-9\]+, \\\[x\[0-9\]+, 2\\\]" 1 } } */`; `/* { dg-final { scan-assembler-times "strb\tw\[0-9\]+, \\\[x\[0-9\]+, 3\\\]" 1 } } */`.
