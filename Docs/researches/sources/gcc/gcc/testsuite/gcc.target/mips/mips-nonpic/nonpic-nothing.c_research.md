# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-nonpic/nonpic-nothing.c

## Purpose
Provides the minimal non-pic callee used as an address and direct-call target.

## Important APIs/Data Structures
Defined entry points/helpers: `nonpic_nothing`.
Global state or fixtures: `hit_nonpic_nothing`.

## Control Flow
Only increments `hit_nonpic_nothing`. There are no branches except the receiver-side equality check and abort path.

## Dependencies
Headers: `mips-nonpic.h`.

## Integration Points
This file participates in the multi-object PIC/non-PIC link matrix and is not meaningful as a standalone translation unit.

## Risks
- These tests rely on exact linkage mode and symbol-address semantics across separately linked PIC and non-PIC objects; toolchain, linker, or relocation-model changes can affect them.

## Test/Build Signals
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
