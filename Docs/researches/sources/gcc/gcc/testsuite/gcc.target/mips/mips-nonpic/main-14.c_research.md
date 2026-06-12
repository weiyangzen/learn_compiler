# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-nonpic/main-14.c

## Purpose
Drive one link-time combination from the MIPS PIC/non-PIC function-pointer test matrix; this variant combines non-PIC direct calls with PIC callback-by-address.

## Important APIs/Data Structures
Defined entry points/helpers: `main`.

## Control Flow
expects one `nonpic_call` hit and one `pic_addr_call` hit. On success it calls `exit(0)`; any mismatch aborts immediately.

## Dependencies
Headers: `mips-nonpic.h`.
Uses `abort` as the failure signal and `exit` for success termination.
Target/ABI dependency is explicit in `dg-options`: `nonpic-call.o pic-addr.o pic-receive-fn-addr.o pic-addr-call.o nonpic-receive-fn-addr.o nonpic-nothing.o pic-nothing.o`.

## Integration Points
This `main` program is only meaningful when linked with the object list encoded in its `dg-options` comment.
It integrates through the shared globals and function prototypes from `mips-nonpic.h`.
The effective target contract is encoded in the dg options: `nonpic-call.o pic-addr.o pic-receive-fn-addr.o pic-addr-call.o nonpic-receive-fn-addr.o nonpic-nothing.o pic-nothing.o`.

## Risks
- These tests rely on exact linkage mode and symbol-address semantics across separately linked PIC and non-PIC objects; toolchain, linker, or relocation-model changes can affect them.

## Test/Build Signals
- DejaGnu directives present: dg-options "nonpic-call.o pic-addr.o pic-receive-fn-addr.o pic-addr-call.o nonpic-receive-fn-addr.o nonpic-nothing.o pic-nothing.o" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
