# Research: sources/gcc/gcc/testsuite/gcc.dg/delay-slot-1.c

## Purpose
This file is a GCC testsuite case for backend delay-slot handling. It uses struct definitions and references, union layout or access, pointer or function-pointer types to keep the stimulus small while forcing the compiler to exercise the `delay-slot-1.c` scenario.

## Important APIs/Data Structures
- Named types: struct offset_v1, struct offset_v2, struct reiserfs_key, struct item_head
- Function definitions: set_offset_v2_k_type, set_le_key_k_type, set_le_ih_k_type, direct2indirect
- Function declarations only: boo
- Attributes/keywords under test: __attribute__, asm

## Control Flow
The file defines 4 function(s). Control flow is still compact, with 2 `if`, which keeps the test focused on emitted metadata rather than runtime behavior.

## Dependencies
- Depends on GCC testsuite `dg-*` machinery to compile the file with specific options and validate the result.

## Integration Points
- Integration stays narrow: the file is a reduced reproduction fed directly into GCC testsuite compilation and result scanning.

## Risks
- Optimization-sensitive debug tests can fail when unrelated optimizer changes alter variable lifetimes, inlining, or line mapping.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-O2" } */
- /* { dg-options "-O2 -mabi=64" { target { mips*-*-linux* && mips64 } } } */
