# Research: sources/gcc/gcc/testsuite/gcc.target/mips/abi-eabi64-long64.c

## Purpose
Acts as a compile-time/assembly-scan regression test for the MIPS backend, checking ABI-sensitive layout, addressing, and calling convention behavior; reusing local scaffolding from `sources/gcc/gcc/testsuite/gcc.target/mips/abi-main.h`.

## Important APIs/Data Structures
Shared local includes: `sources/gcc/gcc/testsuite/gcc.target/mips/abi-main.h`.

## Control Flow
Control flow is intentionally minimal and mostly straight-line; the value of the file comes from the target options and resulting emitted code rather than from complex source logic.

## Dependencies
Local dependencies: `sources/gcc/gcc/testsuite/gcc.target/mips/abi-main.h`. Harness dependencies: the exact `dg-options` backend configuration.

## Integration Points
The file integrates with the MIPS backend by driving ABI, ISA, CPU, or PIC-specific lowering and checking the resulting code or runtime behavior. It is part of a local test family that shares scaffolding via `sources/gcc/gcc/testsuite/gcc.target/mips/abi-main.h`.

## Risks
Shared local scaffolding means one helper/header change can invalidate a whole sibling family.

## Test/Build Signals
Option surface: `dg-options "-mabi=eabi -mgp64 -mlong64"`.
