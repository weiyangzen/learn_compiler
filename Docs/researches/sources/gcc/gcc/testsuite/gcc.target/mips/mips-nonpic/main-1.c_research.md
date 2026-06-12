# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-nonpic/main-1.c

## Purpose
Drive one link-time combination from the MIPS PIC/non-PIC function-pointer test matrix; this variant calls both no-op entry points directly.

## Important APIs/Data Structures
Defined entry points/helpers: `main`.

## Control Flow
checks `hit_nonpic_nothing == 1` and `hit_pic_nothing == 1` after invoking `nonpic_nothing` and `pic_nothing`. On success it calls `exit(0)`; any mismatch aborts immediately.

## Dependencies
Headers: `mips-nonpic.h`.
Uses `abort` as the failure signal and `exit` for success termination.
Target/ABI dependency is explicit in `dg-options`: `pic-nothing.o nonpic-nothing.o`.

## Integration Points
This `main` program is only meaningful when linked with the object list encoded in its `dg-options` comment.
It integrates through the shared globals and function prototypes from `mips-nonpic.h`.
The effective target contract is encoded in the dg options: `pic-nothing.o nonpic-nothing.o`.

## Risks
- These tests rely on exact linkage mode and symbol-address semantics across separately linked PIC and non-PIC objects; toolchain, linker, or relocation-model changes can affect them.

## Test/Build Signals
- DejaGnu directives present: dg-options "pic-nothing.o nonpic-nothing.o" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
