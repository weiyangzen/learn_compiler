# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/pragma-optimize.c

## Purpose
Target-specific regression test for GCC PowerPC code generation.

## Important APIs/Data Structures
Defined functions: static. File-scope state includes x.

## Control Flow
Control flow is organized around helper routine(s) static; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended.

## Dependencies
Harness dependencies: options=-O2 -mlong-double-128 -mabi=ibmlongdouble.

## Integration Points
Integration is limited to the GCC testsuite harness and the target-specific backend selected by the file-local directives.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: options=-O2 -mlong-double-128 -mabi=ibmlongdouble. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

