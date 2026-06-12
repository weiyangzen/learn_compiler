# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/htm-1.c

## Purpose
This file validates PowerPC hardware transactional memory support, either by compiling HTM builtins/intrinsics to the expected instructions or by running a small behavioral check against HTM status encodings.

## Important APIs/Data Structures
`__builtin_tbegin`, `__builtin_tcheck`, `__builtin_tendall`, `__builtin_tresume`, `__builtin_tsuspend`, `abort`, `main`, `if`

## Control Flow
Key entry points are `main`, `if`, `if`. It also contains 9 conditional branch site(s), which are usually the code patterns the backend is expected to optimize or fuse.

## Dependencies
Headers: `#include <stdlib.h>`, `#include <htmintrin.h>`. Target gates: `/* { dg-require-effective-target powerpc_htm_ok } */`. Build options: `/* { dg-options "-mhtm" } */`.

## Integration Points
The test also integrates with GCC's HTM intrinsic headers, covering both the GNU builtin surface and the XL-compatibility wrapper layer where applicable. Runnable cases integrate with the execution harness as well, using `abort()` to turn any semantic mismatch into a hard test failure.

## Risks
Runnable cases mix semantic validation with hardware availability, so missing runtime support can mask backend intent.

## Test/Build Signals
Mode: `/* { dg-do run { target { powerpc*-*-* && htm_hw } } } */`.
