# Research: sources/gcc/gcc/testsuite/gcc.dg/spill-1.c

## Purpose
This caused an ICE during register spilling when targeting thumb. There are 8 registers available for arithmetic operations (r0-r7) r7 is the frame pointer, and r0-r3 are used to pass arguments. Combine was extending the lives of the arguments (in r0-r3) up until the call to z. This leaves only 3 regs free which isn't enough to preform the doubleword addition. Prevents a register-spilling regression in a constrained register-allocation case.

## Important APIs/Data Structures
Defined functions: foo.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The source records a previously fragile optimization or front-end corner case that could regress without obvious symptoms elsewhere.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2 -fno-omit-frame-pointer`.
