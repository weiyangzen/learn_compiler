# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-nonpic/nonpic-receive-fn-addr.c

## Purpose
Validates that a passed function pointer equals the canonical non-pic target.

## Important APIs/Data Structures
Defined entry points/helpers: `nonpic_receive_fn_addr`.

## Control Flow
Compares the incoming pointer against `&nonpic_nothing` and aborts on mismatch. There are no branches except the receiver-side equality check and abort path.

## Dependencies
Headers: `mips-nonpic.h`.
Uses `abort` as the failure signal.

## Integration Points
This file participates in the multi-object PIC/non-PIC link matrix and is not meaningful as a standalone translation unit.
It integrates by comparing a received function address against the canonical symbol address exported from another object file.

## Risks
- These tests rely on exact linkage mode and symbol-address semantics across separately linked PIC and non-PIC objects; toolchain, linker, or relocation-model changes can affect them.

## Test/Build Signals
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
