# Research: sources/gcc/gcc/testsuite/gcc.dg/sso/memcpy-1.c

## Purpose
Provides companion layout checks or shared definitions for the scalar_storage_order runtime micro-suite under gcc.dg/sso/.

## Important APIs/Data Structures
Defined functions: native_to_big_endian, native_to_little_endian, main. Typedefs uint8_t, uint32_t, val. Key compiler/runtime entry points include __builtin_bswap32, __builtin_abort, __builtin_memcpy. Relevant file-scope state includes typedef unsigned char uint8_t; typedef unsigned int uint32_t.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes loop constructs (2 while, 2 do) and 3 conditional checks.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source. It participates in the scalar_storage_order micro-suite, where shared fixtures and byte dumps let multiple files validate one storage-order contract from different angles.

## Risks
The key risk is layout drift: a copy, field assignment, or initialization that ignores scalar storage order will change the dumped bytes immediately.

## Test/Build Signals
dg-do expects `run`.
