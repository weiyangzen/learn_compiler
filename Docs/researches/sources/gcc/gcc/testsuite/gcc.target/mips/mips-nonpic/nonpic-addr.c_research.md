# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-nonpic/nonpic-addr.c

## Purpose
Implements the non-pic address sender for the non-pic receiver.

## Important APIs/Data Structures
Defined entry points/helpers: `nonpic_addr`.
Global state or fixtures: `hit_nonpic_addr`.

## Control Flow
Calls `nonpic_receive_fn_addr(&nonpic_nothing)` and then increments `hit_nonpic_addr`. There are no branches except the receiver-side equality check and abort path.

## Dependencies
Headers: `mips-nonpic.h`.

## Integration Points
This file participates in the multi-object PIC/non-PIC link matrix and is not meaningful as a standalone translation unit.
It integrates by comparing a received function address against the canonical symbol address exported from another object file.

## Risks
- These tests rely on exact linkage mode and symbol-address semantics across separately linked PIC and non-PIC objects; toolchain, linker, or relocation-model changes can affect them.

## Test/Build Signals
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
