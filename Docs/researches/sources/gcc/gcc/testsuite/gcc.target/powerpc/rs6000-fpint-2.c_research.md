# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/rs6000-fpint-2.c

## Purpose
Target-specific regression test for GCC PowerPC code generation. It is primarily a compile/link regression, so the observable behavior is whether GCC accepts the source and produces the expected diagnostics, dumps, or assembler patterns.

## Important APIs/Data Structures
Defined functions: foo. File-scope state includes x.

## Control Flow
Control flow is organized around helper routine(s) foo; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended.

## Dependencies
Harness dependencies: modes=compile { target powerpc*-*-darwin* powerpc*-*-linux*; options=-mno-powerpc-gfxopt -mpowerpc64.

## Integration Points
Integration is limited to the GCC testsuite harness and the target-specific backend selected by the file-local directives.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: modes=compile { target powerpc*-*-darwin* powerpc*-*-linux*; options=-mno-powerpc-gfxopt -mpowerpc64. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

