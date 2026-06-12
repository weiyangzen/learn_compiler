# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/atomic-inst-ops.inc

## Purpose
This include file is a macro factory for the AArch64 atomic-instruction code-generation tests. It centralizes type aliases and the repetition logic that expands one atomic operation definition into many width/model combinations.

## Important APIs/Data Structures
Important items are the typedefs for integer widths up through `__int128`, plus the macro layers `FNNAME`, `TEST_M1`, `TEST_M2`, `TEST_TY`, `TEST_MODEL`, `TEST_MODEL_M1`, `TEST_MODEL_M2`, `TEST_TWO`, and `TEST_ONE`. There are no standalone functions in this file. Important local types: `typedef unsigned char uchar;`; `typedef unsigned short ushort;`; `typedef unsigned int uint;`; `typedef long long longlong;`; `typedef unsigned long long ulonglong;`; `typedef __int128_t int128;`; `typedef __uint128_t uint128;`. Key macros: `FNNAME`; `TEST_M1`; `TEST_M2`; `TEST_TY`; `TEST_MODEL`; `TEST_MODEL_M1`; `TEST_MODEL_M2`; `TEST_TWO`; `TEST_ONE`.

## Control Flow
Control flow is purely preprocessor-driven. Consumer files define an operation macro, choose `TEST_ONE` or `TEST_TWO`, include this file, and let the macro lattice instantiate many concrete wrapper functions.

## Dependencies
Its only dependencies are the consumer files that include it and the C preprocessor. It is not a standalone translation unit and carries no DejaGnu directives of its own.

## Integration Points
This file is the integration point shared by `atomic-inst-cas.c`, `atomic-inst-ldadd.c`, `atomic-inst-ldlogic.c`, and `atomic-inst-swp.c`. It encodes the naming and expansion contract that lets those tests stay compact while still covering many memory orders and operand widths.

## Risks
Because so many tests depend on it, a macro bug here can invalidate an entire family at once. Its behavior is also implicit, which makes failures harder to trace from generated function names back to the template logic.

## Test/Build Signals
The file has little or no local DejaGnu metadata; its role is mainly as a helper/include body consumed by other tests.
